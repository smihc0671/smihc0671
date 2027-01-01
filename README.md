# Hi, I'm Semih Can Kasar 👋

Computer Engineering student at **TED University**, building software from low-level camera pipelines on embedded Linux to full-stack web applications and AI agent tooling.

Most of my work falls into three areas:

- **Embedded & real-time vision:** multi-camera capture, shared memory and Qt/C++ applications on NVIDIA Jetson
- **AI agent tooling:** controlling and supervising AI coding agents, with human approval built in
- **Full-stack development:** web applications with authentication, solid data models and automated tests

## 🚀 Featured Projects

| Project | What it is | Built with |
|---|---|---|
| 🎥 [MultiCam Studio](https://github.com/smihc0671/multicam-studio) | Four-camera panoramic viewer and recorder | C++17, Qt 5, OpenCV, V4L2 |
| ⚡ [MultiCameraShm](https://github.com/smihc0671/multi-camera-shm) | Low-latency camera pipeline over shared memory | C/C++, System V IPC, V4L2, Qt 5 |
| 🤖 OffRun AI *(private)* | Control platform for AI coding agents on Windows | TypeScript, Fastify, React, SQLite |
| 🚗 [Auto Service Appointment System](https://github.com/smihc0671/auto-service-appointment-system) | Booking and workshop management for a real business | React, Firebase, Playwright |
| 🌍 [Air Quality Monitoring & Alert System](https://github.com/smihc0671/air-quality-monitoring-alert-system) | AQI analysis with automated alerts | C#, ASP.NET MVC, SQL Server |

### 🎥 MultiCam Studio

A Qt desktop application that shows and records **four V4L2 cameras at once** as a single panoramic live view. Built for an NVIDIA Jetson Orin NX.

- Device, pixel format, resolution and rotation settings for each camera
- Raw frame decoding with OpenCV for UYVY, YUYV, NV16, Bayer, grayscale and RGB formats
- Separate recordings per camera, one stitched panoramic recording, or both
- Pause/resume, timed recording and a timestamp on every frame

🔗 [View Repository](https://github.com/smihc0671/multicam-studio)

### ⚡ MultiCameraShm

A capture pipeline that normalizes **up to four cameras** to a common UYVY format and shares synchronized frame groups between processes through a **System V shared-memory ring buffer**.

- One capture thread per camera; only the newest frame is kept, so latency does not accumulate
- Timestamp spread measured in every frame group, with a warning when cameras drift apart
- Automatic V4L2 mode selection, with direct copy when no conversion is needed
- Separate Qt viewer, terminal reader and raw-frame monitor
- Simulation mode for development without cameras

🔗 [View Repository](https://github.com/smihc0671/multi-camera-shm)

### 🤖 OffRun AI

A Windows-first platform for managing, monitoring and interacting with AI coding agents through one security-focused interface.

- Human approval for agent actions, with role-based and project-level authorization
- Live activity over Server-Sent Events in a responsive Progressive Web App
- Native Windows process ownership and lifecycle management through the Win32 API
- Persistent state and controlled recovery
- TypeScript monorepo with **1,200+ passing automated tests** in GitHub Actions

**Status:** In active development. The source code is private.

### 🚗 Auto Service Appointment System

An online appointment and workshop management platform developed for **Saygılı Ford**, an automotive repair and maintenance workshop.

- Available times calculated from vehicle model, service duration, working hours and workshop capacity
- Booking without a customer account
- Protected admin panel for appointments, services and workshop settings
- Firestore Security Rules that separate customer and administrator access
- End-to-end and security tests with Playwright

🔗 [View Repository](https://github.com/smihc0671/auto-service-appointment-system)

### 🌍 Air Quality Monitoring & Alert System

A database-driven web application for exploring global air quality data. Team project for the Database Systems course at TED University.

- AQI classification and automatic alerts for hazardous conditions
- Relational design normalized to 3NF, with SQL triggers and integrity constraints
- Separate user and administrator roles
- Dashboard, search, filtering, sorting and pagination

🔗 [View Repository](https://github.com/smihc0671/air-quality-monitoring-alert-system)

## 🛠️ Technical Skills

| Area | Technologies & Concepts |
|---|---|
| Languages | C, C++, C#, TypeScript, JavaScript, Python, SQL, PowerShell |
| Embedded & Systems | NVIDIA Jetson, Embedded Linux, V4L2, Shared Memory (IPC), Multithreading, Win32 API |
| Computer Vision & Video | OpenCV, GStreamer, Multi-Camera Systems, Real-Time Video |
| Desktop | Qt 5, CMake |
| Frontend | React, Vite, HTML, CSS, Progressive Web Apps |
| Backend | Node.js, Fastify, ASP.NET MVC, REST APIs, Server-Sent Events |
| Databases | SQL Server, PostgreSQL, SQLite, Firestore, Entity Framework |
| Cloud & DevOps | Firebase, Docker, Kubernetes, Git, GitHub Actions |
| Testing | Vitest, Playwright, Testing Library, Integration and E2E Testing |
| Security | Authentication, RBAC, ACLs, Firestore Security Rules, Secret Scanning |

## 🎓 Education

**TED University**, B.Sc. in Computer Engineering

## 📫 Connect with Me

- LinkedIn: [Semih Can Kasar](https://www.linkedin.com/in/semih-can-kasar-1a07722a1/)
- GitHub: [@smihc0671](https://github.com/smihc0671)
- Gmail: s3mihcan71@gmail.com
