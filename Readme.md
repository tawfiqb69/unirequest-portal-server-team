# UniRequest – Backend

UniRequest is a university request and approval management system that helps students submit requests online, upload supporting documents, and track their application status. Reviewers can manage submissions, while administrators oversee users, categories, and system activities.

## Live Application

- **Frontend:** https://unirequest-portal-client-team.vercel.app
- **Backend:** https://unirequest-portal-server-team.onrender.com

## Team Members

| Member | Student ID |
|---|---|
| SM Tawfiq | 20234203043 |
| Richi Binte Forhad | 20234203008 |
| SK Tanvir | 20234203012 |
| MD Ibrahim Sheikh | 20234203021 |
| MD Sajedul Islam | 20234203034 |

## Technology Stack

- **Runtime:** Node.js
- **Backend:** Express.js 5
- **Database:** MongoDB Atlas
- **Authentication:** Better Auth, JWT, JOSE
- **Document Storage:** Cloudinary
- **Profile Image Storage:** ImgBB
- **Other Packages:** CORS, Dotenv, Multer

## Key Features

- RESTful API for the UniRequest application.
- JWT verification and role-based authorization.
- Student request submission and request history.
- Document uploads with file type and size validation.
- Reviewer workflow for reviewing, approving, and rejecting requests.
- Admin APIs for managing users, roles, categories, and requests.
- Request search, filtering, and sorting.
- Dashboard statistics and request tracking.
- Secure profile photo upload.

## User Roles

- **Student:** Submit requests, upload documents, and track request status.
- **Reviewer:** Review submitted requests and approve or reject them with remarks.
- **Admin:** Manage users, roles, categories, and system activities.

## Installation & Setup

### 1. Clone the repository

```bash
git clone YOUR_SERVER_REPOSITORY_URL
cd YOUR_SERVER_REPOSITORY_FOLDER
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env` file in the project root:

```env
PORT=5000
DB_URI=your_mongodb_connection_string
CLIENT_URL=http://localhost:3000

CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret

IMGBB_API_KEY=your_imgbb_api_key
```

Use the deployed frontend URL as `CLIENT_URL` in the production environment.

### 4. Start the server

```bash
npm start
```

For local development, you can also run:

```bash
nodemon index.js
```

The backend will run at:

```text
http://localhost:5000
```

## Database

- **Database:** `unirequest-portal`
- **Database Provider:** MongoDB Atlas
- The application uses MongoDB collections to manage users, categories, requests, and request history.

## Deployment

The backend is deployed on **Render**, and the frontend is deployed on **Vercel**.

**Production Backend:** https://unirequest-portal-server-team.onrender.com

---

Developed collaboratively as part of the UniRequest university project.