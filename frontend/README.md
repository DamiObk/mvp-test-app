# MVP Test App — Full Stack Docker Deployment

This project is a simple full‑stack MVP consisting of a **Node.js/Express backend** and a **React + Vite frontend**, deployed using **Docker Compose** inside GitHub Codespaces.

The goal of this MVP is to demonstrate:
- A working backend API
- A working frontend UI
- Containerization using Docker
- Multi‑service orchestration using Docker Compose
- Deployment inside GitHub Codespaces

---

## 🚀 Tech Stack

### Backend
- Node.js
- Express
- REST API
- Port: **4000**

### Frontend
- React
- Vite
- Nginx (for production hosting)
- Port: **5173**

### DevOps
- Docker
- Docker Compose
- GitHub Codespaces

---

## 📁 Project Structure

mvp-test-app/
├── backend/
│    ├── Dockerfile
│    ├── package.json
│    └── src/
├── frontend/
│    ├── Dockerfile
│    ├── package.json
│    └── src/
└── docker-compose.yml

Code

---

## 🐳 Docker Setup

### Backend Dockerfile

```dockerfile
FROM node:18
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 4000
CMD ["npm", "start"]
Frontend Dockerfile
dockerfile
FROM node:20 AS build
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
docker-compose.yml
yaml
services:
  backend:
    build: ./backend
    container_name: mvp-backend
    ports:
      - "4000:4000"
    volumes:
      - ./backend:/app
    command: ["npm", "start"]

  frontend:
    build: ./frontend
    container_name: mvp-frontend
    ports:
      - "5173:80"
    depends_on:
      - backend
▶️ Running the App
Inside Codespaces:

bash
docker compose up --build
Then open the ports:

Frontend → 5173

Backend → 4000

✅ Features
Fully containerized full‑stack app

Automatic multi‑service orchestration

Production‑ready frontend served via Nginx

Live backend API

Runs entirely inside GitHub Codespaces

📌 Author
Dami — Full Stack Developer

Code

---

# 📝 **Sprint Reflection (submission‑ready)**

```markdown
# Sprint Reflection

During this sprint, my main goal was to successfully containerize a full‑stack application and run it using Docker Compose inside GitHub Codespaces. I achieved this by breaking the work into clear steps: setting up the backend, setting up the frontend, creating Dockerfiles for both services, and finally orchestrating everything with a docker‑compose.yml file.

One challenge I faced was the frontend failing to build inside Docker due to Vite’s new bundler requiring Node 20+. My container was using Node 18, which caused build errors. I solved this by updating the frontend Dockerfile to use Node 20, which immediately fixed the issue. This taught me the importance of matching runtime versions between local development and container environments.

Another challenge was ensuring Docker Compose could correctly locate the Dockerfiles. I initially named them incorrectly, which caused build failures. Renaming them to the exact required format (“Dockerfile”) resolved the issue.

Overall, I learned how to:
- Structure a full‑stack project for containerization  
- Write Dockerfiles for both backend and frontend  
- Use multi‑stage builds for production frontend hosting  
- Debug container build errors  
- Use Codespaces as a cloud development environment  

By the end of the sprint, I had a fully working multi‑container application running in Docker, which met all the requirements for the MVP.




