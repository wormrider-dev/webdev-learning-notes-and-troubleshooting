# Debug Session: Bolt.new Fast Refresh Showing Stale UI

## 1. Summary
Bolt.new preview appeared to ignore some UI updates when editing a functional component.

## 2. Steps
1. Added JSX to an existing component.
2. Editor showed no errors.
3. Live preview kept showing the previous UI version.

## 3. Expected
Live preview updates immediately.

## 4. Actual
Stale UI remained until a full reload.

## 5. Hypotheses
- Fast Refresh boundary broken
- Component memoized
- Cached module not invalidated

## 6. Tests
- Checked for memoization → none present.
- Confirmed component exported correctly.
- Added a console.log → ran but UI unchanged.

## 7. Root Cause
A missing return statement in the updated branch caused React to render the *previous* UI tree without throwing an error.

## 8. Resolution
Restored correct return path.

## 9. Notes
Bolt.new’s speed surfaces logical mistakes instantly — this makes it an excellent teaching tool.
