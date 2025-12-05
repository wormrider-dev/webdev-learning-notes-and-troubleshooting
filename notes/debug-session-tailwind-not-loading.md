# Debug Session: Tailwind Classes Not Rendering

## 1. Summary
Tailwind CSS utilities were not applying despite correct installation steps.

## 2. Reproduction
1. Installed Tailwind via npm.
2. Added directives to input.css.
3. Started Vite dev server.
4. No styles appeared.

## 3. Expected
Tailwind utilities should appear.

## 4. Actual
Bare HTML with no styling.

## 5. Environment
- Tailwind 3.x
- Vite
- Windows 10 / WSL2

## 6. Hypotheses
- PostCSS config missing
- Incorrect file paths
- Vite not watching CSS
- Missing import in main file

## 7. Tests
- Opened DevTools → styles panel showed no Tailwind classes.
- Checked `main.jsx` → CSS file was not imported.
- Added `import './index.css';` → Tailwind rendered immediately.

## 8. Root Cause
CSS entry file wasn’t included in the bundle.

## 9. Resolution
Ensure Tailwind input file is imported at least once in the project.

## 10. Notes
Small omissions like missing imports are very common during setup—support engineers frequently guide users through this exact fix.
