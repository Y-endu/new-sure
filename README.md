# DD-Merchant-Dream-Project

滴滴商家梦想功能

This repository previously contained a minimal scaffold for a Spring Boot (Maven, Java 17) backend and a Vue 3 + Vite frontend. The files imported here come from the feature/springboot-vue-scaffold branch of Y-endu/DD-Merchant-Dream-Project.

What I added:

- backend/: Spring Boot backend scaffold with a sample /api/health endpoint
- frontend/: Vue 3 + Vite frontend that calls the backend /api/health endpoint

Quick start (local):

1) Backend (requires MySQL or change to H2 in application.properties):

   cd backend
   mvn spring-boot:run

2) Frontend:

   cd frontend
   npm install
   npm run dev

Open http://localhost:5173
