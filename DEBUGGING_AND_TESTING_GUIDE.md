# Approval Workflow - Debugging & Testing Guide

## Fixes Applied ✅

### 1. **RequestCard Component - Action Buttons Added**
- **File**: `deskflow-web/src/components/common/RequestCard.tsx`
- **Changes**:
  - ✅ Added `Button` import from `@/components/ui/button`
  - ✅ Destructured missing props: `showActions`, `approveLabel`, `onApprove`, `onReject`, `onComplete`
  - ✅ Added action button rendering section at the end of CardContent

### 2. **PendingApprovalPage - Fixed Undefined Variable**
- **File**: `deskflow-web/src/pages/PendingApprovalPage.tsx`
- **Changes**:
  - ✅ Changed `hrApprovedRequests.length` to `pendingRequests.length`

---

## How the Approval Flow Now Works

```
┌─────────────────────────────────────────────────────────────────┐
│                 APPROVAL WORKFLOW - FIXED                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  Manager Creates Request → Approves                              │
│  Status: MANAGER_APPROVED                                        │
│  ↓                                                               │
│  ✅ HR sees "Approve" & "Reject" buttons [FIX APPLIED]           │
│  ↓                                                               │
│  HR clicks "Approve"                                             │
│  Calls: POST /api/requests/{id}/hr-approve                      │
│  Status: HR_APPROVED                                            │
│  ↓                                                               │
│  ✅ Center Head sees "Approve" & "Reject" buttons [FIX APPLIED]  │
│  ↓                                                               │
│  Center Head clicks "Approve"                                    │
│  Calls: POST /api/requests/{id}/center-head-approve             │
│  Status: CENTER_HEAD_APPROVED                                   │
│  ↓                                                               │
│  Help Desk sees "Mark Complete" button                           │
│  ↓                                                               │
│  Help Desk executes & marks complete                            │
│  Status: COMPLETED                                              │
│                                                                   │
└─────────────────────────────────────────────────────────────────┘
```

---

## Testing the Fixes

### **Step 1: Frontend Testing**

#### 1a. Test Button Visibility

1. **Log in as HR user**
2. Navigate to **Pending Review** page
3. **Verify buttons appear:**
   - Should see green "Approve" button
   - Should see red "Reject" button
   - Buttons should be in a row at the bottom of each request card

4. **Log in as Center Head user**
5. Navigate to **Pending Approval** page
6. **Verify buttons appear:**
   - Should see green "Approve" button
   - Should see red "Reject" button

#### 1b. Test Button Functionality

1. **Test Approve Button**:
   - Click "Approve" on a manager-approved request
   - **Expected**: Toast message "Request {id} approved and forwarded to Center Head"
   - Page should refresh to remove the request from the list

2. **Test Reject Button**:
   - Click "Reject" on a request
   - **Expected**: Toast message "Request {id} has been rejected"
   - Page should refresh

#### 1c. Monitor Network Requests

1. Open DevTools (F12) → Network tab
2. Approve a request
3. **Verify POST request is made**:
   - Request URL: `/api/requests/{id}/hr-approve` (for HR)
   - Request URL: `/api/requests/{id}/center-head-approve` (for Center Head)
   - Response status: 200 OK
   - Response body: Should contain updated request with new status

---

### **Step 2: Database Testing**

#### 2a. Verify Status Changes in Database

Before approval:
```sql
SELECT id, status, requester_id FROM seat_change_requests 
WHERE id = 'YOUR-REQUEST-ID';
-- Expected status: MANAGER_APPROVED (or manager_approved)
```

After HR approval:
```sql
SELECT id, status, hr_remarks, hr_approval_date FROM seat_change_requests 
WHERE id = 'YOUR-REQUEST-ID';
-- Expected status: HR_APPROVED (or hr_approved)
-- hr_approval_date should be recent timestamp
```

After Center Head approval:
```sql
SELECT id, status, center_head_remarks, center_head_approval_date FROM seat_change_requests 
WHERE id = 'YOUR-REQUEST-ID';
-- Expected status: CENTER_HEAD_APPROVED (or center_head_approved)
```

#### 2b. Check Bulk Requests

```sql
SELECT id, status, hr_remarks FROM bulk_seat_change_requests 
WHERE id = 'YOUR-BULK-REQUEST-ID';
```

---

### **Step 3: Backend Logging**

Add these temporary logs to debug approval issues:

#### In `deskflow-api/app/routes/requests.py`

**Before HR approval endpoint (Line ~720)**:
```python
logger.info(f"[HR APPROVE] Attempting to approve request_id={request_id}")
logger.info(f"[HR APPROVE] Current request status: {request.status}")
logger.info(f"[HR APPROVE] User role: {current_user.get('role')}")
```

**After HR approval endpoint (Line ~740)**:
```python
logger.info(f"[HR APPROVE] SUCCESS - Request {request_id} now has status: {request.status}")
```

**Before Center Head approval endpoint (Line ~840)**:
```python
logger.info(f"[CENTER HEAD APPROVE] Attempting to approve request_id={request_id}")
logger.info(f"[CENTER HEAD APPROVE] Current request status: {request.status}")
logger.info(f"[CENTER HEAD APPROVE] Expected status: HR_APPROVED")
```

#### Run Backend with Logs

```bash
cd deskflow-api
python -u main.py 2>&1 | tee debug.log
```

Monitor the logs while approving:
```bash
tail -f debug.log | grep "APPROVE"
```

---

### **Step 4: Specific Request Type Testing**

#### Test Single Request Approval

1. Create a single employee seat change request
2. Manager approves it
3. **HR approves it** → Should see "Approved and forwarded to Center Head"
4. **Center Head approves it** → Should see "Approved and sent to Help Desk"

#### Test Bulk Request Approval

1. Create a bulk request (3+ employees)
2. Manager approves it
3. **HR approves it** → Should see "Bulk request approved and forwarded to Center Head"
4. **Center Head approves it** → Should see "Bulk request approved and sent to Help Desk"

---

## Troubleshooting Checklist

### Issue: Buttons Still Don't Appear

```
□ Check browser console for errors (F12 → Console)
□ Verify RequestCard component was saved correctly
□ Hard refresh browser (Ctrl+Shift+R or Cmd+Shift+R)
□ Clear browser cache and local storage
□ Rebuild frontend: npm run build
□ Check that showActions={true} is passed from PendingReviewPage/PendingApprovalPage
```

### Issue: Buttons Appear but Don't Work

```
□ Check Network tab (F12 → Network) for failed API requests
□ Verify auth token is present in request headers
□ Check backend logs for approval endpoint errors
□ Verify current_user has correct role in database
□ Check if request status is exactly matching expected value (case-sensitive)
```

### Issue: Buttons Work but Request Doesn't Change Status

```
□ Check database after approval - is status actually changing?
□ Look for SQL constraint errors in backend logs
□ Verify no duplicate request IDs in database
□ Check if request is soft-deleted or archived
□ Verify hr_approval_date is being set correctly
```

### Issue: HR Can Approve but Center Head Cannot

```
□ Verify Center Head user has 'center_head' role in database:
  SELECT id, email, role FROM users WHERE email = 'centerhead@company.com';

□ Check if request status is actually HR_APPROVED in database
□ Verify center_head user has permission in role-based checks
□ Check for type mismatch: "HR_APPROVED" vs "hr_approved" vs "HrApproved"
```

---

## Frontend Debugging Tips

### Add Temporary Console Logs to RequestCard

**File**: `deskflow-web/src/components/common/RequestCard.tsx`

Add this after the function definition:
```typescript
export function RequestCard({ 
  request,
  showActions,
  approveLabel,
  onApprove,
  onReject,
  onComplete,
  className 
}: RequestCardProps) {
  // Debug logging
  if (showActions) {
    console.log('[RequestCard] Action buttons enabled for request:', {
      requestId: request.id,
      status: request.status,
      showActions,
      hasOnApprove: !!onApprove,
      hasOnReject: !!onReject,
      hasOnComplete: !!onComplete,
    });
  }
  
  const handleApproveClick = () => {
    console.log('[RequestCard] Approve clicked for:', request.id);
    if (onApprove) onApprove(request.id);
  };

  // ... rest of component
```

Then update button onClick handlers:
```typescript
<Button
  onClick={handleApproveClick}
  // ... rest of button props
>
```

### Monitor Request Status in Real-time

Create a simple status monitor component:

```typescript
// Add to PendingReviewPage.tsx
useEffect(() => {
  console.log('[PendingReviewPage] Current requests:', 
    pendingRequests.map(r => ({ id: r.id, status: r.status }))
  );
}, [pendingRequests]);
```

---

## Expected Test Results After Fix

| Test Case | Expected Result | Status |
|-----------|-----------------|--------|
| HR page loads | Shows manager-approved requests with buttons | ✅ |
| Center Head page loads | Shows HR-approved requests with buttons | ✅ |
| Click Approve as HR | Request approved, moves to Center Head queue | ✅ |
| Click Approve as Center Head | Request approved, moves to Help Desk | ✅ |
| Click Reject | Request rejected, removed from queue | ✅ |
| Bulk request approval | All employees in bulk request get approved | ✅ |
| API request payload | Contains correct request ID and remarks | ✅ |
| Database status | Updates to next status after approval | ✅ |

---

## Performance Notes

- No performance impact from this fix
- Button rendering is lightweight
- No additional API calls (same endpoints are used)
- Action button callbacks are simple function calls

---

## Rollback Plan (If Needed)

If the fix causes issues:

1. **Revert RequestCard.tsx changes**:
   ```bash
   git checkout deskflow-web/src/components/common/RequestCard.tsx
   ```

2. **Revert PendingApprovalPage.tsx changes**:
   ```bash
   git checkout deskflow-web/src/pages/PendingApprovalPage.tsx
   ```

3. **Rebuild frontend**:
   ```bash
   npm run build
   ```

