# Campus Event Manager
**A centralized hub for campus life and event coordination.**

Welcome to the official documentation for the **Campus Event Manager**. This web-based platform is designed to bridge the gap between student organizations and the student body, providing a seamless way to create, discover, and manage campus events.

[[/images/homepage.png]]


## Project Overview
The Campus Event Manager has recently advanced from a functional prototype to a fully deployed, production-ready system. By integrating modern cloud-based architecture and AI-driven features, we have created a seamless experience for students to discover activities and for organizations to manage their campus presence in real-time.

### Key Achievements & Completed Goals
* **Full-Stack Integration**: The project features a polished frontend hosted on **Cloudflare Pages** communicating seamlessly with a **serverless backend** powered by **Cloudflare Workers**.
* **Persistent Data Storage**: We have transitioned from temporary local storage to a robust **MongoDB Atlas** database, ensuring all user and event data is securely stored and managed.
* **AI-Enhanced Workflow**: We implemented an **AI Event Description Generator** using the **Google Gemini API**, allowing organizers to autofill polished event details from short prompts.
* **Automated Notifications**: A comprehensive email system is live via the **SendGrid API**, handling everything from account registration updates to RSVP confirmations and event approvals.
* **Enterprise-Grade Security**: The platform now uses **JWT-based authentication**, **Bcrypt password hashing**, and role-based protected routes to ensure data integrity and user privacy.


## The Final Tech Stack
Our architecture demonstrates a strong understanding of modern, scalable web development:
* **Frontend**: HTML/JS/CSS, fully polished and deployed via Cloudflare Pages.
* **Backend**: Hono framework running on Cloudflare Workers (Serverless).
* **Database**: MongoDB Atlas utilizing the native driver for high-performance data operations.
* **External APIs**: Google Gemini (AI), SendGrid (Email), and Cloudflare (Hosting/Security)