# Debug Session: React State Causing Re-Render Loop

## 1. Summary
A simple React component triggered an infinite re-render loop after adding a `useEffect` intended to sync state with props.

## 2. Steps to Reproduce
1. Created component with `useState` initialized from props.
2. Added `useEffect(() => setValue(props.value), [value])`
3. App became unresponsive.

## 3. Expected
State updates only when props change.

## 4. Actual
Infinite loop caused memory spike and UI freeze.

## 5. Environment
- React: 18.x
- Dev environment: Vite
- Browser: Chrome 124

## 6. Initial Thoughts
- Dependency array may be incorrect.
- `setValue` always triggers a re-render.
- `useEffect` firing too often.

## 7. Tests
- Logged `value` inside useEffect → value changed every render.
- Changed dependency from `[value]` to `[props.value]` → loop stopped.

## 8. Root Cause
The effect was watching state *instead of* the prop it intended to mirror. Each render triggered a new state update, causing the loop.

## 9. Resolution
Use:
useEffect(() => {
setValue(props.value);
}, [props.value]);


## 10. Notes
This is a frequent beginner mistake. Clear teaching moment for how dependency arrays work.
