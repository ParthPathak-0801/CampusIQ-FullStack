# CampusIQ

CampusIQ is a student performance and attendance portal. The React frontend uses an Express API to sign in and load the faculty directory. Charts outside the directory use illustrative figures. The six directory records are fictional. Never enter real student information in this demo.

## Try both roles

| Role | ID | Password | Walkthrough |
| --- | --- | --- | --- |
| Student | STU2024001 | Student@123 | Open Attendance, Marks and SGPA & CGPA. |
| Faculty | FAC1024 | Faculty@123 | Open Students, switch to CSE-B and search for Meera. |

Download and extract [CampusIQ-Source.zip](CampusIQ-Source.zip) for the editable frontend, backend, test suite and package lockfiles. Netlify extracts this archive automatically during its build.

## Run locally with Node 24 and npm

From the project root, run these commands in PowerShell.

```powershell
npm ci --prefix backend
npm ci --prefix frontend
node backend/build-key.mjs
node backend/test.mjs
npm run build --prefix frontend
```

For the writable local API, run the next commands in the first terminal. The random signing key lasts for this process. SQLite writes to backend/data when started through npm. Keep that directory private.

```powershell
$env:JWT_SECRET = node -p "require('node:crypto').randomBytes(48).toString('hex')"
npm start --prefix backend
```

In a second terminal run 
pm run dev --prefix frontend` and visit http://localhost:5173. Use GET http://localhost:4000/api/health to check the API. Only use these shared demo accounts on a test system.

## Publish the demonstration

Import the GitHub branch containing netlify.toml into a new Netlify project. Keep the base directory at the repository root. The build installs both lockfiles, compiles React and generates a private signing key for the serverless function. Keep VITE_API_URL unset. Use Node 24 for builds and functions. No external database or disk is required. The API accepts logins and reads, and rejects record changes. Each cold start recreates the same six fictional students. Redeploying rotates the default signing key.

After deployment check /api/health and both logins. In Students, CSE-A should show four records and CSE-B two. The student token must receive HTTP 403 on /api/students. The test script exercises these checks locally against the function adapter.

## Source map

- frontend/src/App.jsx contains the dashboards and directory.
- backend/src/db.js defines SQLite tables and sample data.
- backend/src/routes contains the login, student, attendance and marks endpoints.
- backend/functions/api.mjs adapts Express to Netlify.
- backend/test.mjs checks the demo API without touching the writable database.

For institutional use, replace shared accounts, scope faculty access by assigned section on the server, connect every chart to verified records, and provide durable storage with backups and audit logging.


