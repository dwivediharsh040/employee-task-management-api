# Manual Test Cases

| TC ID | Test Scenario | Input | Expected Result | Status |
|------|---------------|-------|----------------|--------|
| TC01 | Register user with valid data | fullName, email, password | User registered successfully | Pass |
| TC02 | Register with missing fields | Missing password | Required field error | Pass |
| TC03 | Register duplicate user | Existing email | User already exists | Pass |
| TC04 | Login with valid credentials | Correct email/password | Login successful + token | Pass |
| TC05 | Login with wrong password | Wrong password | Invalid credentials | Pass |
| TC06 | Login with missing fields | Missing email | Validation error | Pass |
| TC07 | Create task with valid token | Task details | Task created successfully | Pass |
| TC08 | Create task without token | No JWT | Unauthorized access | Pass |
| TC09 | Get all tasks | Valid token | List of tasks | Pass |
| TC10 | Get single task | Valid task ID | Task details | Pass |
| TC11 | Get task with invalid ID | 123abc | Invalid task ID | Pass |
| TC12 | Update task | Change status | Task updated | Pass |
| TC13 | Delete task | Valid task ID | Task deleted | Pass |
| TC14 | Access with invalid JWT | Fake token | Invalid token | Pass |
| TC15 | Access another user task | Different user task ID | Unauthorized access | Pass |