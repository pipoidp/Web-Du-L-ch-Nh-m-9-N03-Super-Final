# Security Specification for Travel Planner

## 1. Data Invariants
- A `TravelPlanDoc` must belong to a user and cannot be modified or read by other users.
- A `Booking` must be associated with a valid user and an existing `planId` (or 'current').
- Users can only manage their own profiles.
- `createdAt` is immutable after creation.
- `updatedAt` must always be the server time on update.

## 2. The "Dirty Dozen" Payloads (Red Team Tests)
1. **Identity Spoofing (Users)**: Try to create/update a user profile with a different UID.
2. **Identity Spoofing (Plans)**: Try to create a plan with a `userId` not matching `request.auth.uid`.
3. **Privilege Escalation**: Try to add an `isAdmin: true` field to a user profile.
4. **Orphaned Record**: Create a booking with a junk `planId`.
5. **Resource Exhaustion**: Send a 1MB string as a `tourName`.
6. **Immutable Violation**: Try to change `createdAt` on a plan update.
7. **Cross-User Read**: Try to list plans belonging to another user.
8. **State Shortcut**: Try to update a booking status directly to 'completed' as a normal user.
9. **Fake Timestamp**: Send a client-side timestamp for `updatedAt`.
10. **Shadow Update**: Add a hidden `verified: true` field to a plan.
11. **ID Poisoning**: Use a 2KB string as a user ID.
12. **PII Leak**: List all users and their emails without authentication.

## 3. Test Runner (Mock)
See `firestore.rules.test.ts` for the implementation plan.
