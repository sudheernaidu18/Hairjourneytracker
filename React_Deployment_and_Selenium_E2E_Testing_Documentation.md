# React Deployment and Selenium E2E Testing Documentation

This document outlines the step-by-step setup, deployment, and testing configuration for the Rooyify React frontend application and Selenium E2E automation suite.

---

## Step 1 — Push Your React Project to GitHub
Inside your project root folder:
```bash
git init
git add .
git commit -m "Initial frontend upload"
git branch -M main
git remote add origin https://github.com/sudheernaidu18/Hairjourneytracker.git
git push -u origin main
```

---

## Step 2 — Install GitHub Pages Package
Inside the `frontend/` project folder:
```bash
npm install gh-pages --save-dev
```

---

## Step 3 — Update package.json
Open `frontend/package.json` and add the following configuration properties:

- **Homepage URL:**
```json
"homepage": "https://sudheernaidu18.github.io/Hairjourneytracker",
```

- **Deployment Scripts:**
Add the following commands inside your `"scripts"` block:
```json
"scripts": {
  "start": "react-scripts start",
  "build": "react-scripts build",
  "predeploy": "npm run build",
  "deploy": "gh-pages -d build"
}
```

---

## Step 4 — Deploy React Project to GitHub Pages
Inside the `frontend/` folder, execute:
```bash
npm run deploy
```
This command:
- Builds the React application.
- Creates a optimized production build directory (`build/`).
- Commits and uploads the bundle files to the `gh-pages` branch.

---

## Step 5 — Enable GitHub Pages
1. Open your repository on GitHub: **[sudheernaidu18/Hairjourneytracker](https://github.com/sudheernaidu18/Hairjourneytracker)**.
2. Navigate to **Settings** → **Pages** (in the sidebar).
3. Under **Build and deployment**:
   - **Source:** Select `Deploy from branch`.
   - **Branch:** Choose `gh-pages` and `/ (root)`.
4. Click **Save**.

---

## Step 6 — Access the Live Application
Once GitHub Pages builds successfully, your application is live at:
👉 **[https://sudheernaidu18.github.io/Hairjourneytracker/](https://sudheernaidu18.github.io/Hairjourneytracker/)**

---

## Step 7 — Configure React Router for GitHub Pages
To prevent `404 Page Not Found` errors when refreshing pages or navigating directly to nested routes on GitHub Pages, use `HashRouter` instead of `BrowserRouter`:

```javascript
// Replace this:
import { BrowserRouter } from 'react-router-dom';

// With this:
import { HashRouter } from 'react-router-dom';
```

Then update your root component wrap element:
```jsx
// Before:
<BrowserRouter>
  <App />
</BrowserRouter>

// After:
<HashRouter>
  <App />
</HashRouter>
```

---

## Step 8 — Rebuild and Redeploy
After implementing the routing changes, redeploy the application:
```bash
npm run build
npm run deploy
```

---

## Step 9 — Verify Deployment
Verify that the following functions load successfully:
- Homepage loads: `https://sudheernaidu18.github.io/Hairjourneytracker/`
- Login page routing works: `https://sudheernaidu18.github.io/Hairjourneytracker/#/login`
- Page refresh loads without throwing 404 errors.

---

## Step 10 — Add Selenium E2E Testing
Install the test runner packages inside `frontend/selenium-tests/`:
```bash
npm install selenium-webdriver mocha --save-dev
```

---

## Step 11 — Create Selenium Test Structure
Ensure files are organized in the following directory layout:
```text
frontend/
│
├── selenium-tests/
│   ├── package.json
│   └── tests/
│       └── login.test.js
```

---

## Step 12 — Add Stable IDs for Automation
To ensure Selenium can query inputs and buttons reliably without changing CSS hooks, add distinct element `id` attributes:
```html
<input id="email" />
<input id="password" />
<button id="login-button" />
```

---

## Step 13 — Run Selenium Test Locally
Execute the Selenium E2E mocha tests locally by running:
```bash
npm run login
```
This script:
- Starts a Headless/GUI Chrome browser instance.
- Navigates to your live application login route.
- populates the login form fields.
- Checks if redirection succeeds.

---

## Step 14 — Setup GitHub Actions
Create the GHA workflow file `.github/workflows/selenium-login.yml` to automatically run tests in GHA container instances on push.

---

## Step 15 — Automatic CI/CD Testing
Whenever code is pushed to your master branch:
```bash
git push
```
The automated CI/CD pipeline triggers:
- Dependency installation.
- Production build validation.
- Web app deployment to GitHub Pages.
- Live URL ping checking.
- Headless Selenium E2E test execution.

---

## Final Architecture
```text
Developer Push
      ↓
GitHub Repository
      ↓
GitHub Actions Trigger
      ↓
Selenium E2E Testing
      ↓
Production Validation
      ↓
Pass / Fail Report
```
