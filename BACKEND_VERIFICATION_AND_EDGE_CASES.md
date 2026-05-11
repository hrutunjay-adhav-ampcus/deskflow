# Approval Workflow - Backend Verification & Edge Cases

## Backend Status Verification

### Check Current Status Values in Database

Run these queries to understand your database status values:

```sql
-- Check distinct status values being used
SELECT DISTINCT status FROM seat_change_requests;
SELECT DISTINCT status FROM bulk_seat_change_requests;

-- Expected output should include:
-- manager_approved
-- hr_approved
-- center_head_approved
-- completed
-- rejected
```

### Verify Status Enum Matches Frontend Expectations

**Backend Status Enum** (`deskflow-api/app/models`):
```python
class RequestStatus(str, Enum):
    PENDING = "pending"
    MANAGER_APPROVED = "manager_approved"
    HR_APPROVED = "hr_approved"
    CENTER_HEAD_APPROVED = "center_head_approved"
    HELP_DESK_COMPLETED = "completed"
    REJECTED = "rejected"
```

**Critical**: Enum values are lowercase with underscores. Frontend converts to lowercase, so this should match.

### Check Role-Based Access Control

```sql
-- Verify users have correct roles
SELECT id, email, role FROM users;

-- Expected roles:
-- manager (can create and approve requests)
-- hr (can approve manager-approved requests)
-- center_head (can approve HR-approved requests)
-- help_desk (can execute approved requests)
-- admin (has all permissions)

-- Verify your test users
SELECT * FROM users WHERE email = 'hr@company.com';
SELECT * FROM users WHERE email = 'centerhead@company.com';
```

---

## Backend Approval Endpoints - Detailed Flow

### 1. HR Approve Endpoint
**File**: `deskflow-api/app/routes/requests.py` (Line ~718)

```python
@router.post("/{request_id}/hr-approve", response_model=SeatChangeRequestResponse)
def hr_approve_request(request_id: UUID, approval: SeatChangeRequestApprove, 
                       current_user: dict = Depends(get_current_user), 
                       db: Session = Depends(get_db)):
    """HR approves the request (works for both regular and bulk requests)"""
    
    # Step 1: Find regular request
    request = db.query(SeatChangeRequest).filter(SeatChangeRequest.id == request_id).first()
    
    # Step 2: Verify status is MANAGER_APPROVED
    if request.status != RequestStatus.MANAGER_APPROVED:
        raise HTTPException(status_code=400, detail="Request must be manager approved first")
    
    # Step 3: Update status to HR_APPROVED
    request.status = RequestStatus.HR_APPROVED
    request.hr_remarks = approval.remarks
    request.hr_approval_date = datetime.utcnow()
    
    # Step 4: Commit changes
    db.commit()
    
    # Step 5: Send notifications
    # ... email and notification logic ...
    
    # Step 6: Return updated request
    return request
```

**What Can Go Wrong**:
- ✗ Request status is not `MANAGER_APPROVED` → HTTP 400
- ✗ Request ID doesn't exist → Returns bulk request path
- ✗ Database commit fails → Transaction rolls back
- ✗ Notification service fails → Still returns success (notifications are non-blocking)

**Debugging**:
```sql
-- Check if request is in correct status before calling HR approve
SELECT id, status, manager_approval_date FROM seat_change_requests 
WHERE id = 'REQUEST-ID';

-- After approval, verify status changed
SELECT id, status, hr_remarks, hr_approval_date FROM seat_change_requests 
WHERE id = 'REQUEST-ID';
```

### 2. Center Head Approve Endpoint
**File**: `deskflow-api/app/routes/requests.py` (Line ~834)

```python
@router.post("/{request_id}/center-head-approve", response_model=SeatChangeRequestResponse)
def center_head_approve_request(request_id: UUID, approval: SeatChangeRequestApprove, 
                                current_user: dict = Depends(get_current_user), 
                                db: Session = Depends(get_db)):
    """Center head approves the request (works for both regular and bulk requests)"""
    
    # Step 1: Find regular request
    request = db.query(SeatChangeRequest).filter(SeatChangeRequest.id == request_id).first()
    
    # Step 2: Verify status is HR_APPROVED
    if request.status != RequestStatus.HR_APPROVED:
        raise HTTPException(status_code=400, 
                          detail=f"Request must be HR approved first. Current status: {request.status}")
    
    # Step 3: Update status to CENTER_HEAD_APPROVED
    request.status = RequestStatus.CENTER_HEAD_APPROVED
    request.center_head_remarks = approval.remarks
    request.center_head_approval_date = datetime.utcnow()
    
    # Step 4: Commit and notify
    db.commit()
```

**Common Errors**:
- ✗ Request status is not `HR_APPROVED` → HTTP 400 with status message
- ✗ Trying to approve a request that was already center-head-approved → HTTP 400

---

## Request Filtering Issues

### Issue: Requests Not Appearing in Pending Pages

**Frontend Filtering Code** (PendingReviewPage.tsx):
```typescript
// HR should see ONLY requests that have been approved by manager
const data = await apiClient.requests.getAll('manager_approved');
```

**What the backend does** (requests.py):
```python
@router.get("/", response_model=list[SeatChangeRequestResponse])
def get_all_requests(status: Optional[str] = None, ...):
    if status:
        # Convert status parameter to RequestStatus enum
        status_enum = RequestStatus(status)
        requests = db.query(SeatChangeRequest).filter(
            SeatChangeRequest.status == status_enum
        ).all()
```

**Potential Issues**:
1. Status parameter case mismatch:
   - Frontend sends: `manager_approved` (lowercase with underscore)
   - Database has: `MANAGER_APPROVED` or `manager_approved`
   - Should work if database uses lowercase

2. Check what's actually being queried:
```sql
-- Find all MANAGER_APPROVED requests
SELECT id, status, employee_id FROM seat_change_requests 
WHERE status = 'manager_approved' OR status = 'MANAGER_APPROVED';

-- If results are empty, status values might be different
SELECT DISTINCT status FROM seat_change_requests;
```

---

## Bulk Request vs Single Request Logic

### Why Bulk Requests Might Show Buttons But Single Requests Don't

**BulkRequestTable** (Works ✓):
- Explicitly destructures `showActions`, `onApprove`, `onReject` (Lines 67-71)
- Renders buttons inside `{showActions && (...)}`
- Passes `showActions={true}` from PendingReviewPage

**RequestCard** (Was Broken, Now Fixed ✓):
- Was NOT destructuring these props (Fixed in this update)
- Was NOT rendering buttons (Fixed in this update)
- Now passes props through correctly

---

## API Client Methods Verification

**File**: `deskflow-web/src/api/client.ts`

### HR Approve Method
```typescript
hrApprove: (requestId: string, remarks?: string) =>
  this.request<any>(`/api/requests/${requestId}/hr-approve`, {
    method: 'POST',
    data: { remarks },
  }),
```

**Verify it's called correctly**:
```typescript
// From PendingReviewPage.tsx
const handleApprove = async (id: string) => {
  try {
    await apiClient.requests.hrApprove(id, 'Approved by HR');
    // ...
  }
};
```

### Center Head Approve Method
```typescript
centerHeadApprove: (requestId: string, remarks?: string) =>
  this.request<any>(`/api/requests/${requestId}/center-head-approve`, {
    method: 'POST',
    data: { remarks },
  }),
```

**Verify it's called correctly**:
```typescript
// From PendingApprovalPage.tsx
const handleApprove = async (id: string) => {
  try {
    await apiClient.requests.centerHeadApprove(id, 'Approved by Center Head');
    // ...
  }
};
```

---

## Database Schema Verification

### Check Request Tables Structure

```sql
-- Check SeatChangeRequest table
DESCRIBE seat_change_requests;

-- Should have these columns:
-- id (UUID, Primary Key)
-- status (VARCHAR/ENUM) - Critical column
-- manager_approval_date (TIMESTAMP)
-- hr_approval_date (TIMESTAMP)
-- hr_remarks (TEXT)
-- center_head_approval_date (TIMESTAMP)
-- center_head_remarks (TEXT)

-- Check BulkSeatChangeRequest table
DESCRIBE bulk_seat_change_requests;

-- Should have similar structure
```

### Check for Constraint Issues

```sql
-- Check if there are any constraints preventing status updates
SHOW CONSTRAINTS FROM seat_change_requests;

-- Look for any triggers that might interfere
SHOW TRIGGERS LIKE '%seat_change%';

-- Check for soft delete columns
SELECT * FROM seat_change_requests 
WHERE id = 'REQUEST-ID' LIMIT 1\G
-- Look for is_deleted, deleted_at, or similar columns
```

---

## Edge Cases to Test

### Edge Case 1: Multiple Approvals of Same Request

```sql
-- Try approving the same request twice
SELECT * FROM seat_change_requests WHERE id = 'REQUEST-ID';
-- Status should be HR_APPROVED after first approval

-- Attempting second approval should return HTTP 400:
-- "Request must be manager approved first"
```

**Expected behavior**: Second approval fails with proper error message

### Edge Case 2: Mixed Status Types

```sql
-- Check if status values are consistently cased
SELECT DISTINCT 
  LOWER(status) as status_lower,
  status as status_original,
  COUNT(*) as count
FROM seat_change_requests 
GROUP BY status;
```

**Expected**: All status values should be lowercase with underscores

### Edge Case 3: Null Status Values

```sql
-- Check for NULL or empty status values
SELECT id, status, created_at FROM seat_change_requests 
WHERE status IS NULL OR status = '';

-- These requests won't match any filters
-- Should be cleaned up or given proper initial status
```

### Edge Case 4: Request ID Format Issues

```sql
-- Verify UUID format consistency
SELECT id, id IS NULL as is_null, LENGTH(CAST(id AS VARCHAR)) as id_length
FROM seat_change_requests 
LIMIT 5;

-- UUID format should be consistent (36 characters for string format)
```

### Edge Case 5: User Role Issues

```sql
-- Verify current user making the approval request has correct role
SELECT 
  id, 
  email, 
  role,
  created_at 
FROM users 
WHERE role IN ('hr', 'center_head');

-- If empty, no users have these roles - need to create them
```

---

## Permission Verification

### Test Endpoint Access Control

```bash
# Test 1: HR user approving manager-approved request (Should work)
curl -X POST http://localhost:8000/api/requests/{request-id}/hr-approve \
  -H "Authorization: Bearer {hr-user-token}" \
  -H "Content-Type: application/json" \
  -d '{"remarks": "Approved by HR"}'
# Expected: 200 OK

# Test 2: Non-HR user trying HR approval (Should fail)
curl -X POST http://localhost:8000/api/requests/{request-id}/hr-approve \
  -H "Authorization: Bearer {non-hr-token}" \
  -H "Content-Type: application/json" \
  -d '{"remarks": "Should fail"}'
# Expected: 403 Forbidden
```

---

## Common Fixes Summary

| Issue | Root Cause | Solution |
|-------|-----------|----------|
| Buttons not showing on single requests | Props not destructured | ✅ Fixed in RequestCard |
| Buttons not showing on bulk requests | Props not destructured | ✅ BulkRequestTable works |
| Page crashes with undefined variable | `hrApprovedRequests` undefined | ✅ Fixed in PendingApprovalPage |
| Requests not filtering correctly | Status value mismatch | Check DB for consistent status values |
| HR approval fails with 400 error | Request not in MANAGER_APPROVED status | Check request status in DB |
| Center Head approval fails with 400 error | Request not in HR_APPROVED status | Check request status in DB |
| User can't see their role's requests | User doesn't have correct role | Add role to user in DB |
| API call returns 401 Unauthorized | Missing or invalid auth token | Check token in localStorage |

---

## Quick Validation Checklist

Before considering the fix complete, verify:

```
Frontend Fixes:
□ RequestCard destructures showActions, onApprove, onReject
□ RequestCard renders approve button with onClick handler
□ RequestCard renders reject button with onClick handler
□ Button import is present in RequestCard
□ PendingApprovalPage uses pendingRequests (not hrApprovedRequests)
□ PendingReviewPage has showActions={true} on RequestCard
□ PendingApprovalPage has showActions={true} on RequestCard

Database/Backend:
□ Requests have status field with proper values
□ Status enum uses lowercase with underscores
□ Test HR user has 'hr' role
□ Test Center Head user has 'center_head' role
□ Authorization checks are in place

End-to-End:
□ Manager can create and approve request
□ HR sees the request in Pending Review page
□ HR clicks approve button and sees success message
□ Request appears in Center Head's Pending Approval page
□ Center Head approves and workflow continues
```

