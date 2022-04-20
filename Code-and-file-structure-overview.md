### File Naming Conventions

GitHub Workflows should be all lowercase with dashes between words: e.g. _deploy-backend.yml_

Pure JavaScript files should be camel cased: e.g. _getUserId.js_, _hello.js_

React component files should be pascal cased: e.g. _NavBar.js_, _PageNotFound.js_

# GitHub Workflows for CI/CD `.github/workflows/`

`deploy-backend.yml` contains the job steps to build and deploy an image of the backend server to GCP Cloud Run.

`deploy-frontend.yml` contains the job steps to build and deploy an image of the frontend server to GCP Cloud Run.

# Backend Server (Node.js) `backend/`

`Dockerfile` is used by `.github/workflows/deploy-backend.yml` to build the backend server image for production deployment.

`public/` contains files which should be statically served by the Node server (e.g. index.html).

`package.json` and `package-lock.json` contain configuration details for the Node application including module type, entry point, and NPM dependencies.

### App Files: `src/`

`src/app.js` is the entry point for the Node app. It configures the SuperTokens authentication service, applies middleware, creates API endpoints, and starts the HTTP server to listen at a specified port.

`src/constants.js` contains app-wide constants. These are typically environment variables (e.g. FRONTEND_URI and SUPERTOKENS_API_KEY).

`src/api/` contains files which implement handler functions for various API endpoints. These functions should be imported into `src/app.js` to be used as a server endpoint.

`src/utils/` contains files which supply helper functions to the rest of the application. This might include a MongoDB interface which enables easy and concise interaction with Scurvy Mango's database.

# Frontend Server (Create React App) `frontend/`

`Dockerfile` is used by `.github/workflows/deploy-frontend.yml` to build the frontend server image for production deployment.

`public/` contains files which should be statically served by the server and can be referenced in index.html using the following syntax: e.g. `%PUBLIC_URL%/favicon.ico`.

`package.json` and `package-lock.json` contain configuration details for the Create React App application including development scripts, build scripts, and NPM dependencies.

`tailwind.config.js` contains Tailwind CSS configurations. See the [official Tailwind CSS docs](https://tailwindcss.com/docs/configuration) for more information.

`postcss.config.js` is added by Tailwind CSS and is unlikely to require any attention.

### App Files: `src/`

`src/index.js` is the entry point for the React app. It instantiates the React Router's BrowserRouter and renders App onto the root element.

`src/index.css` is called by index.js and provides global CSS properties for the app. It's primary purpose is to import Tailwind CSS's style sheets.

`src/constants.js` contains app-wide constants. These are typically environment variables (e.g. REACT_APP_BACKEND_URI).

`src/App.js` initializes SuperTokens for session authentication and sets up browser routing.

`src/pages/` contains React components which are intended to be rendered as pages by the browser router.

`src/components/` contains React components which are intended as UI sub-components (e.g. NavBar).

`src/api/` contains JS files which implement functions to make API calls to the backend server.

`src/utils/` contains JS files which implement non-HTTP-request helper functions to be used anywhere in the app (e.g. getting the current SuperTokens' session user ID).

`src/assets/` contains asset files which can be used throughout the app (e.g. mango logo, placeholder images).

**NOTES ON STYLING WITH CSS:** 

* If a page or component requires its own CSS file, place the a css file with the same name as the component in the same directory, then import it into the component (e.g. `src/components/NavBar.js` and `src/components/NavBar.css`). 
* In the rare case than CSS rules need to be used in several pages and cannot be resolved using Tailwind CSS classes, they should be placed in `src/index.js` with copious comments detailing its function and usage locations.