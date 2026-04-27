# Technical Breakdown
This page provides an in-depth look at the architecture, data flow, and security protocols of the **Campus Event Manager**. The system has evolved into a full-stack, serverless application integrated with modern cloud services.

## Backend
The backend is built on a serverless architecture designed for high performance and secure data handling. By leveraging the **Hono** framework on **Cloudflare Workers**, the system achieves a lightweight yet powerful API layer that scales automatically.

### Core Architecture & Framework
The serverless API allows individual functions, or Routes, execute in response to HTTP requests without the need for a traditional, always-on server.
* **Hono Framework**: This was selected for its extreme speed and native compatibility with Cloudflare Worlers. It handles all routing logic, ensuring that requests from the frontend reach the correct controller.
* **MongoDB Atlas**: Instead of using a heavy ORM, the backend communicates directly with MongoDB Atlas using the native driver. This minimizes latency and allows for complex queries on the **Users**, **Events**, and **RSVPs** collections.

### Security and Authentication Flow
Security is managed through a multi-layered approach to protect sensitive user data and campus information.
* **JWT-Based Authentication**: Upon a successful login, the server issues a JSON Web Token (JWT). This token is stored by the client and included in the header of subsequent requests, allowing for stateless session persistence.
* **Bcrypt Password Hashing**: User passwords are never stored as plain text. The backend uses the Bcrypt algorithm to hash passwords during registration and verify them during login, protecting them against credential theft.
* **Role-Based Access Control**: Middleware functions intercept requests to protected routes. For example, a request to the `/api/events:id/approve` endpoint will be rejected unless the JWT payload confirms the user has the `Admin` role.

### API & Third-Party Integrations
The backend serves as a secure gateway for several external services:
* **Google Gemini API**: To prevent exposing your API key in the frontend code, the backend hosts a specific endpoint that proxies requests to Gemini. It takes the organizer's prompt, adds system instruction for the desired tone, and returns the polished description.
* **SendGrid Email System**: Triggered by specific database events (like a successful RSVP or an Admin approval), the backend calls the SendGrid API to dispatch formatted emails to users.
* **Environment Variables**: Sensitive credentials like `MONGODB_URI` and `SENDGRID_API_KEY` are stored securely within the Cloudflare environment, never appearing in the source code.


## Frontend
The frontend has evolved from a collection of static prototypes into a fully completed and polished user interface. By utilizing **Jekyll** for local development and **Cloudflare Pages** for global deployment, the frontend provides a fast, responsive, and secure experience for all user roles.

### UI/UX Design & Framework
The interface is designed to be consistent and user-friendly, ensuring that students and organizers can navigate the platform with zero friction.
* **Polished Frontend**: The entire frontend has been refined to provide a professional look and feel across all pages.
* **Responsive Dashboard Structure**: The dashboards for Students, Organizers, and Admins have been restructured to be fully responsive, ensuring accessibility on both desktop and mobile devices.
* **Dynamic Event Display**: The main landing page features a dynamic display that pulls live event data from the backend to show real-time updates to users.

### Key Frontend Functionality
The frontend does more than just display information; it handles complex logic to interact with the serverless backend API.
* **Role-Based Routing**: The system implements intelligent routing to ensure users are directed to the correct dashboard (Admin, Organizer, or User) immediately upon login.
* **Session Persistence**: Using modern web standards, the frontend ensures that users stay logged into the system even after a page refresh.
* **API Communication**: The frontend is configured to communicate seamlessly with the Cloudflare Workers backend to handle authentication, event management, and RSVP actions.
* **AI Integration UI**: We developed a popup-based modal for the **AI Event Description Generator**. This UI handles the API calls to the backend and includes logic to prevent spam requests and automatically close once the generation is complete.

### Testing & User Experience
To guarantee a high-quality product, the frontend underwent rigorous testing focused on the user's journey.
* **Navigation Fixes**: We identified and resolved a multitude of bugs related to communication between the dashboards and the homepage, ensuring a smooth flow across the site.
* **Input Validation**: The frontend enforces strict validation for all forms (Login, Registration, Event Creation) to prevent empty fields or invalid data from being sent to the server.
* **User Feedback**: The UI provides clear feedback for actions, such as RSVP confirmations and registration updates, often accompanied by automated email notifications triggered via the backend.