# Individual project: Server Phonebook

## Description:

**Server Phonebook** is the back-end server for a contact management system. It provides a secure `RESTful API` for storing, organizing, and filtering personal and business contacts, handling user registration and login, integrating `Google OAuth 2.0`, recovering passwords via email (`SMTP` + `Handlebars`), and managing contact and user photos via `Cloudinary`.

## Features:

1. **Authentication, Google OAuth & Password Recovery:**
   - User registration and login with `bcrypt` password hashing and dual-token `MongoDB` sessions (`15-minute` access token + `30-day` refresh token in `httpOnly`, `Secure`, `SameSite=None` cookies).
   - Quick sign-up and login via `Google OAuth 2.0` (`google-auth-library`).
   - Password recovery via time-limited `JWT` reset tokens (`5 minutes`) delivered in compiled `Handlebars` email templates (`Nodemailer` + `SMTP`).
   - Endpoints:
     - `POST /auth/register` — register a new user account.
     - `POST /auth/login` — authenticate user and start a session.
     - `POST /auth/refresh` — refresh expired access tokens via `refreshToken` cookies.
     - `POST /auth/logout` — terminate active session and clear cookies.
     - `GET /auth/get-oauth-url` — generate `Google OAuth 2.0` authorization URL.
     - `POST /auth/confirm-oauth` — authenticate or register user with a `Google` authorization code.
     - `POST /auth/send-reset-email` — send password reset link to user email.
     - `POST /auth/reset-pwd` — set a new password using a valid `JWT` reset token.

2. **Contact Storage, Categorization & Filtering:**
   - Persistent storage of user-scoped contacts with `name`, `phoneNumber` (`+380XXXXXXXXX` validation), `email`, `contactType` (`work`, `home`, `personal`), `isFavourite` flag, and `photo`.
   - Filtering contacts by favorite status (`GET /contacts?isFavourite=true|false`).
   - Endpoints (protected by `authenticate` and `isValidId` middlewares):
     - `GET /contacts` — retrieve user's contact list with optional favorite filtering.
     - `POST /contacts` — create a new contact with optional photo upload (`Multer`).
     - `PATCH /contacts/:contactId` — update contact details or photo.
     - `DELETE /contacts/:contactId` — delete a contact.

3. **User Profile & Direct Email Messaging:**
   - Update user profile fields (`name`, `email`, `password`) and upload a profile photo (`Multer` + `Cloudinary` or local `/uploads`).
   - Send formatted HTML emails (`Handlebars` + `Nodemailer`) directly from the application.
   - Endpoints (protected by `authenticate` middleware):
     - `PATCH /user/:userId` — update user profile data and avatar.
     - `POST /user/send-message` — send an email message using a Handlebars template.

4. **Validation, Logging & Security:**
   - Strict request body validation using `Joi` schemas (`auth`, `contacts`, `user`).
   - HTTP request logging with `pino-http` (`pino-pretty`) and centralized error handling (`http-errors`).

## Architecture:

1. **Database (`MongoDB` & `Mongoose`):**
   - `users` — user profiles (`name`, `email`, hashed `password`, `photo`, timestamps).
   - `contacts` — contact entries (`name`, `phoneNumber`, `email`, `isFavourite`, `contactType`, `userId`, `photo`, timestamps).
   - `sessions` — active authentication sessions (`userId`, `accessToken`, `refreshToken`, expiration timestamps).

2. **Cloud & Local Media Storage:**
   - `Cloudinary` integration for cloud image hosting (`ENABLE_CLOUDINARY=true`) with automatic fallback to local static file storage (`/uploads`).

3. **Layered Project Structure:**
   - `routers/` — Express route definitions (`/auth`, `/contacts`, `/user`).
   - `controllers/` — HTTP request handling, file extraction, and JSON responses.
   - `services/` — database operations, email templating, and OAuth token verification.
   - `middlewares/` — session authentication, `ObjectId` validation, `Joi` body validation, `Multer` uploads, and error handlers.
   - `templates/` — `Handlebars` HTML email templates (`reset-password-email.html`, `message.html`).

## Getting Started:

### Environment Variables (`.env`)

Create a `.env` file in the root directory:

```env
PORT=3000
APP_DOMAIN=http://localhost:5173
BECKEND_DOMAIN=http://localhost:3000

MONGODB_USER=your_mongodb_user
MONGODB_PASSWORD=your_mongodb_password
MONGODB_URL=your_cluster.mongodb.net
MONGODB_DB=phonebook

JWT_SECRET=your_jwt_secret

SMTP_HOST=https://example.com
SMTP_PORT=587
SMTP_USER=your_smtp_user
SMTP_PASSWORD=your_smtp_password
SMTP_FROM=noreply@example.com

GOOGLE_AUTH_CLIENT_ID=your_google_client_id
GOOGLE_AUTH_CLIENT_SECRET=your_google_client_secret

ENABLE_CLOUDINARY=true
CLOUD_NAME=your_cloudinary_name
API_KEY=your_cloudinary_api_key
API_SECRET=your_cloudinary_api_secret
```

### Installation & Running

```bash
# Install dependencies
npm install

# Run in development mode (with Nodemon)
npm run dev

# Run in production mode
npm start
```

## Stages of development:

1. **API & Schema Design:**
   - Designed `Mongoose` schemas (`users`, `contacts`, `sessions`) and RESTful endpoints.
   - Built middleware for session authentication, `ObjectId` checks, `Joi` validation, and error handling.

2. **Functionality & Integrations:**
   - Implemented contact CRUD operations, favorite filtering, `Google OAuth 2.0`, `SMTP` email delivery with `Handlebars` templates, and `Cloudinary` photo uploads.

3. **Testing & Deployment:**
   - Tested all endpoints via `Postman` and deployed the server on `Render`.

## Advantages of the server side:

- **Scalability:** Efficiently handles large contact libraries and concurrent user sessions.
- **Security:** Combines `bcrypt` password hashing, `httpOnly` cookie sessions, short-lived `JWT` password reset tokens, and `Google OAuth 2.0`.
- **Clean Architecture:** Modular separation of routes, controllers, services, validation schemas, and email templates.
- **Flexible Media Hosting:** Seamless switching between `Cloudinary` cloud storage and local uploads.

## Technologies used:

1. **Programming languages:**
   - `JavaScript (ES6+ Modules)`

2. **Frameworks and Libraries:**
   - `Node.js`
   - `Express.js`
   - `Mongoose`
   - `Joi` (schema validation)
   - `Multer` (file uploads)
   - `jsonwebtoken` & `bcrypt`
   - `google-auth-library` (`OAuth 2.0`)
   - `Nodemailer` & `Handlebars` (HTML emails)
   - `cookie-parser`, `cors`, `dotenv`, `http-errors`, `pino-http`

3. **Database & Cloud Storage:**
   - `MongoDB`
   - `Cloudinary`

4. **Development & Deployment:**
   - `Nodemon` & `ESLint`
   - `Postman`
   - `Git` & `GitHub`
   - `Render`

---

**Server Phonebook** provides a reliable, secure, and well-structured `RESTful API` for managing personal and business contacts, supporting `Google OAuth 2.0` login, `JWT` password recovery, favorite filtering, email notifications, and cloud photo storage via `Cloudinary`.
