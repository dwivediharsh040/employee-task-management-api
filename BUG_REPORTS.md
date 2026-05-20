# Bug Reports / Improvements

## 1. Task Ownership Security
Issue:
Earlier authenticated users could access tasks of other users by ID.

Fix:
Added user ownership validation.

---

## 2. Invalid MongoDB Object ID
Issue:
Invalid IDs caused server errors.

Fix:
Added mongoose ObjectId validation.

---

## 3. Missing Global Error Middleware
Issue:
Errors were handled inconsistently.

Fix:
Implemented centralized error middleware.

---

## 4. Missing Input Validation
Improvement:
Add stronger email/password validation.

---

## 5. Pagination & Search
Improvement:
Add pagination and search APIs for scalability.