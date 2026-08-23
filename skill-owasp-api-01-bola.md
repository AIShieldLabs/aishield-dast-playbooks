---
name: owasp-api-01-bola
description: |
  Detect and prevent Broken Object Level Authorization (BOLA/IDOR) vulnerabilities.
  Triggers when designing or reviewing object access controls, user resource fetching,
  or API endpoints that accept object IDs. Mapped to NIST AC-6, CWE-639, ISO 27001 A.9.1.
  
  Use in: Stage 2 (Design), Stage 3 (Build review), Stage 4 (Test scenarios)
---

# OWASP API #1: Broken Object Level Authorization (BOLA)

**Also known as:** IDOR (Insecure Direct Object References)

User can access objects they don't own by manipulating IDs in requests.

## When to Use

- Designing REST endpoints that reference user resources (e.g., `/api/users/{id}/profile`)
- Reviewing code that fetches objects by ID without authz checks
- Testing API endpoints before deployment
- Incident: User reported seeing another user's data

## The Problem

```
GET /api/users/123/profile?token=alice
→ Returns: { id: 123, name: "Bob", email: "bob@example.com", credit_card: "..." }

Attack: Change ID
GET /api/users/124/profile?token=alice
→ Should: 403 Forbidden
→ Actually: { id: 124, name: "Charlie", email: "charlie@example.com", ... }
```

**Impact:** Unauthorized data access, privacy breach, compliance violation (GDPR/CCPA)

---

## Design Checklist

### Principle: Verify ownership before returning object

- [ ] **Authorization before data fetch**
  - WRONG: `user = db.get(User, id); return user.to_json()`
  - RIGHT: `user = db.get(User, id); if user.owner_id != current_user.id: raise 403; return user.to_json()`

- [ ] **All object-referencing endpoints require authz check**
  - GET `/users/{id}` → check ownership
  - GET `/orders/{id}` → check current_user can see this order
  - GET `/projects/{id}/tasks/{task_id}` → check both levels

- [ ] **Authz checks cannot be bypassed by:**
  - Changing query params: `?user_id=123` (should use current_user from token)
  - Changing object ID in path: `/users/999` (verify 999 belongs to requester)
  - Changing HTTP method: PATCH instead of GET doesn't skip authz
  - Admin endpoints: `/admin/users/{id}` requires BOTH admin role AND ownership check

- [ ] **Use consistent authz patterns**
  - Extract current_user from token (not from request body)
  - Define owner = object.owner_id or object.created_by_id
  - Check: `if owner != current_user.id: raise 403`
  - Apply same check to all CRUD ops (Create, Read, Update, Delete)

- [ ] **IDs are non-sequential and non-guessable**
  - WRONG: `/users/1, /users/2, /users/3` (trivial enumeration)
  - RIGHT: `/users/550e8400-e29b-41d4-a716-446655440000` (UUIDs)
  - Alternative: ULIDs, hashids, or opaque tokens

- [ ] **Collection endpoints also check:**
  - `/users/{id}/orders` → return only orders for user {id}
  - `/projects/{id}/members` → return only if requester is project member

- [ ] **Soft deletes don't bypass authz**
  - Deleted objects: if object.deleted_at is not null, treat as 404
  - Prevent: accessing deleted objects via direct ID

- [ ] **Pagination doesn't leak data**
  - `/orders?page=1` → return only current user's orders
  - NOT: return all orders paginated (and filter client-side)

---

## Code Patterns

### ✗ VULNERABLE

```python
# Pattern 1: No authz at all
@app.get("/api/users/{user_id}")
def get_user(user_id: int):
    user = db.query(User).filter(User.id == user_id).first()
    return user.to_json()  # Anyone can get any user's profile

# Pattern 2: Authz in query string (attacker controls)
@app.get("/api/orders/{order_id}")
def get_order(order_id: int, user_id: int):
    order = db.query(Order).filter(Order.id == order_id).first()
    if order.user_id != user_id:  # But user_id comes from request!
        raise 403
    return order.to_json()

# Pattern 3: Admin check doesn't replace ownership
@app.get("/api/users/{user_id}")
def get_user(user_id: int, current_user: User = Depends(get_current_user)):
    if current_user.role != "admin":  # Only admin can view... but returns ANY user
        raise 403
    user = db.query(User).filter(User.id == user_id).first()
    return user.to_json()  # Should also check: is current_user viewing themselves?

# Pattern 4: Authz on GET but not on UPDATE
@app.get("/api/profile/{user_id}")
def get_profile(user_id: int, current_user: User = Depends(get_current_user)):
    if user_id != current_user.id:
        raise 403
    user = db.query(User).filter(User.id == user_id).first()
    return user.to_json()  # Protected

@app.patch("/api/profile/{user_id}")
def update_profile(user_id: int, data: dict):
    user = db.query(User).filter(User.id == user_id).first()
    user.email = data.email  # No authz check! Attacker can modify any user
    db.commit()
    return user.to_json()
```

### ✓ SECURE

```python
from functools import wraps
from fastapi import HTTPException, status, Depends
from fastapi.security import HTTPBearer, HTTPAuthCredential
import jwt

security = HTTPBearer()

def get_current_user(credentials: HTTPAuthCredential = Depends(security)) -> User:
    token = credentials.credentials
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=["HS256"])
        user_id = payload.get("sub")
        user = db.query(User).filter(User.id == user_id).first()
        if not user:
            raise HTTPException(status_code=401, detail="Invalid token")
        return user
    except jwt.InvalidTokenError:
        raise HTTPException(status_code=401, detail="Invalid token")

def verify_object_ownership(resource_type: str):
    """Decorator: Verify current_user owns the requested object"""
    def decorator(func):
        @wraps(func)
        async def wrapper(*args, **kwargs):
            current_user = kwargs.get("current_user")
            resource_id = kwargs.get(f"{resource_type}_id")
            
            resource = db.query(RESOURCE_MODELS[resource_type]).filter(
                getattr(RESOURCE_MODELS[resource_type], "id") == resource_id
            ).first()
            
            if not resource or resource.owner_id != current_user.id:
                raise HTTPException(status_code=403, detail="Forbidden")
            
            return await func(*args, **kwargs)
        return wrapper
    return decorator

# Pattern: Authz on all CRUD operations
@app.get("/api/users/{user_id}")
@verify_object_ownership("user")
def get_user(user_id: int, current_user: User = Depends(get_current_user)):
    user = db.query(User).filter(User.id == user_id).first()
    return user.to_json()

@app.patch("/api/users/{user_id}")
@verify_object_ownership("user")
def update_user(user_id: int, data: dict, current_user: User = Depends(get_current_user)):
    user = db.query(User).filter(User.id == user_id).first()
    user.email = data.email
    db.commit()
    return user.to_json()

@app.delete("/api/users/{user_id}")
@verify_object_ownership("user")
def delete_user(user_id: int, current_user: User = Depends(get_current_user)):
    user = db.query(User).filter(User.id == user_id).first()
    db.delete(user)
    db.commit()
    return {"status": "deleted"}

# Collections: Only return objects the user owns
@app.get("/api/orders")
def list_orders(current_user: User = Depends(get_current_user)):
    orders = db.query(Order).filter(Order.user_id == current_user.id).all()
    return [order.to_json() for order in orders]

# Nested resources: Verify both parent and child
@app.get("/api/projects/{project_id}/tasks/{task_id}")
def get_task(project_id: int, task_id: int, current_user: User = Depends(get_current_user)):
    project = db.query(Project).filter(Project.id == project_id).first()
    if not project or project.owner_id != current_user.id:
        raise HTTPException(status_code=403)
    
    task = db.query(Task).filter(Task.id == task_id, Task.project_id == project_id).first()
    if not task:
        raise HTTPException(status_code=404)
    
    return task.to_json()
```

---

## CWE / NIST Mapping

- **CWE-639:** Authorization Bypass Through User-Controlled Key
- **CWE-285:** Improper Authorization
- **NIST AC-6:** Least Privilege (no unnecessary access)
- **NIST AC-3:** Access Enforcement (mediate all access)
- **ISO 27001 A.9.1:** Access Control Policy

---

## Testing Checklist (DAST Scenarios)

### Scenario 1: Direct ID Manipulation
```bash
curl -H "Authorization: Bearer alice_token" \
  https://api.example.com/api/users/999/profile
# Expected: 403 Forbidden
# Vulnerable: 200 OK + user 999's data
```

### Scenario 2: ID Enumeration
```bash
# Loop through IDs 1-100, measure response times
for i in {1..100}; do
  time curl -s -H "Authorization: Bearer token" \
    https://api.example.com/api/users/$i | jq .email
done
# Vulnerable: Can enumerate all users + response time leaks existence
# Secure: Consistent 403 for unauthorized access
```

### Scenario 3: Admin Bypass
```bash
# As regular user, try admin endpoint
curl -H "Authorization: Bearer user_token" \
  https://api.example.com/admin/users/5
# Expected: 403 Forbidden
# Vulnerable: 200 OK + user 5's data
```

### Scenario 4: Soft Delete Access
```bash
# After deleting own resource, try to access it
curl -H "Authorization: Bearer token" \
  https://api.example.com/api/orders/123
# After owner deletes order 123:
# Expected: 404 Not Found
# Vulnerable: 200 OK + order data
```

---

## Real-World Incident Examples

**Example 1: GitHub API BOLA (2021)**
- Endpoint: `GET /repos/{owner}/{repo}/compare/{base}...{head}`
- Attack: Change {owner} to any org, compare private repos
- Fix: Added authz check verifying requester's access to both repos

**Example 2: Instagram IDOR (2019)**
- Endpoint: `GET /api/v1/users/{user_id}/` (private accounts)
- Attack: Change {user_id}, bypass follower check
- Fix: Return only if user.is_private == false OR requester follows user

**Example 3: Slack API BOLA**
- Endpoint: `POST /api/conversations.info?channel={channel_id}`
- Attack: Request info on private channels you don't belong to
- Fix: Verify current_user.id in channel.members before responding

---

## References

- OWASP API Security Top 10: https://owasp.org/www-project-api-security/
- OWASP IDOR Prevention: https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_References_Prevention_Cheat_Sheet.html
- CWE-639: https://cwe.mitre.org/data/definitions/639.html
- PortSwigger IDOR: https://portswigger.net/web-security/access-control/idor
