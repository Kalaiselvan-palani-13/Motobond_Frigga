# Motobond Industries - Inventory System

Live site: https://motobondweb-frontend.onrender.com
(First load may take 30-60 seconds because it runs on a free server.)

## Demo login (for review only)

Employee: demoemployee / demoemp@2005
Admin: demoadmin / demoadmin@2005

Click "Employee / Admin Login" on the home page and sign in.

## Features
- Add stock, cut tape, mark damaged rolls
- Archive, restore and delete records
- Stock history and live inventory overview
- Separate Employee and Admin access

## Tech stack
React, Vite, Node.js, Express, MongoDB. Deployed on Render.


## CodeZero – Project Findings
1. Project architecture analysis
CodeZero identified the following technologies:
- Frontend: React 19 and Vite.
- Backend: Node.js and Express.js.
- Database: MongoDB with Mongoose.
- Application: MotoBond Industries Inventory Management System.
It identified features including employee and admin login, inventory management, stock addition, tape cutting, damaged stock management, archive and restore, deletion, and stock history.
2. Security and code review findings
CodeZero identified 10 issues:
Severity	Finding
Critical	Inventory and history API endpoints lack authentication and authorization.
Critical	Frontend route protection relies on sessionStorage, which users can modify.
High	Login does not create a secure server-side session or token.
High	Tape-cut operation may have a race condition.
High	Roll ID generation using document count may cause ID collisions.
Medium	API does not have rate limiting.
Medium	Decimal validation accepts scientific notation.
Medium	Permanent deletion lacks sufficient validation.
Medium	Raw database errors may be exposed to clients.
Medium	Product catalogue information is duplicated.

3. Authentication verification
CodeZero checked the backend and found that these endpoints lacked authentication middleware:
- POST /api/rolls/bulk
- PUT /api/rolls/:rollId/cut
- PUT /api/rolls/:rollId/damage
- POST /api/rolls/archive
- POST /api/rolls/restore
- POST /api/rolls/delete
It also found that the login endpoint only returned a role and did not establish a server-side session.
4. Security implementation plan
CodeZero proposed:
- Implementing server-side sessions using express-session and connect-mongo.
- Creating authentication middleware.
- Protecting inventory and history APIs.
- Allowing employees to perform operational activities.
- Restricting restore and permanent deletion to administrators.
- Updating frontend API requests to include credentials.
- Adding authentication and authorization tests
5. Responsive UI review request
* Analyze mobile responsiveness.
* Analyze tablet responsiveness.
* Analyze desktop responsiveness.
* Identify layout problems.
* Improve the UI without changing existing features or business logic.
* Run the frontend build and report changes.
