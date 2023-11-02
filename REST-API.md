This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

# Auth Routes
* POST /api/auth/login
* POST /api/auth/signup
* GET /api/auth/logout

# User Routes
* GET /api/users/me
* PUT /api/users/me
* DELETE /api/users/me

# Application Routes
* GET /api/applications
* POST /api/applications
* PUT /api/applications/:applicationId
* DELETE /api/applications/:applicationId


# Files Routes
* GET /api/applications/:applicationId/files
* POST /api/applications/:applicationId/files
* PUT /api/files/:fileId
* DELETE /api/files/:fileId

# Steps Routes
* GET /api/applications/:applicationId/steps
* POST /api/applications/:applicationId/steps
* PUT /api/steps/:fileId
* DELETE /api/steps/:fileId
