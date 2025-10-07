🌿 GOG – Game of Greens

Sustainability Initiative Management System

A sustainability-focused platform built using Next.js, designed to encourage environmental contributions through a structured initiative-based ecosystem. GOG connects individuals, franchises, and organizations under a unified system that rewards meaningful participation with GreenPoints.

🚀 Tech Stack

Frontend: Next.js, React.js, Tailwind CSS, Zustand / Context API
Backend: Node.js, Express.js
Database: MongoDB (Masterdata-driven architecture)
Deployment: AWS EC2, Nginx, PM2
Other Tools: JWT Authentication, Mongoose, Bcrypt, Axios

⚙️ Key Features
🧩 1. Role-Based Authentication

GOG supports four distinct user roles, each with specific permissions and dashboards:

Admin: Full control over users, initiatives, and platform configurations.

Sub-Admin: Manages franchises and oversees assigned areas or domains.

Franchise: Creates and manages sustainability initiatives in their designated region.

User: Selects domains and areas of interest, contributes to initiatives, and earns GreenPoints.

Authentication and access control are implemented using JWT tokens with middleware-based validation for each role.

🌱 2. Initiative-Based Ecosystem

At onboarding, users select their preferred domain (e.g., Clean Energy, Waste Reduction, Reforestation) and area (geographical location).
The system then suggests initiatives aligned with these preferences.

Each initiative is backed by masterdata, defining:

Domain & sub-domain

Area or region

Contribution type (volunteering, resources, funding, etc.)

Ownership and status

This ensures data consistency, modular structure, and simplified management across all modules.

🤝 3. Referral & Contribution System

GOG includes a built-in referral mechanism to promote organic community growth:

Users can refer others to join the platform.

Users may request to contribute to active initiatives.

Once the initiative owner approves a contribution, the user is rewarded with GreenPoints.

GreenPoints serve as recognition for active participation and can unlock higher contribution tiers or rewards.

🧱 4. Scalable & Modular Architecture

Built on Next.js for seamless SSR and optimized frontend performance.

Masterdata-driven backend ensures dynamic dropdowns and reusable reference data across all initiative modules.

REST APIs with Express.js, secured using JWT and environment-based configurations.

Deployed on AWS EC2, served via Nginx, and managed with PM2 for uptime reliability.

Modular structure supports future expansions like leaderboards, community drives, and event tracking.

🧠 Highlights

✅ Masterdata-powered initiative creation and management
✅ Secure multi-role authentication with token-based access
✅ Referral-based community growth system
✅ Contribution approval flow with GreenPoints rewards
✅ Fully deployed and scalable on AWS infrastructure

🌐 Deployment

Frontend: Next.js app hosted on AWS EC2 with Nginx reverse proxy
Backend: Node.js API managed by PM2 for continuous operation

📸 Dashboard Preview
<p align="center"> <span style="display:inline-block; text-align:center; width:60%;"> <strong>🌿 GOG Dashboard</strong><br/> <img src="https://github.com/Bgtbala/GOG---Game-Of-Greens/blob/main/GOGScreenshots/gogDashboard.png?raw=true" alt="GOG Dashboard" width="100%"/> </span> </p>
