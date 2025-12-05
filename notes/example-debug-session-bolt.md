# Example Debug Session: Bolt.new Environment Issue

## 1. Summary
While testing Bolt.new, a component failed to render after a quick iteration. The preview window displayed a blank screen with no visible error.

## 2. Reproduction
1. Created a new Bolt.new React project.
2. Added a stateful component.
3. Updated the component using fast refresh.
4. Preview window went blank.

## 3. Expected
Component updates should reflect immediately.

## 4. Actual
Blank preview with silent failure.

## 5. Environment
- Browser: Chrome 123
- Tool: Bolt.new (React quickstart)
- OS: Windows 10 / WSL2

## 6. Initial Theories
- Possibly a silent runtime error
- Fast-refresh breaking component state
- Missing export in the updated component

## 7. Tests
- Opened DevTools → Console showed an error: "Rendered fewer hooks than expected"
- Reverted to previous state → preview returned
- Corrected hook order → fixed

## 8. Root Cause
Hooks were conditionally rendered during edits.

## 9. Resolution
Avoid conditional hook placement. Provide the corrected snippet.

## 10. Notes
Bolt.new updates extremely fast, so small hook mistakes surface immediately. Great teaching moment for new devs.
