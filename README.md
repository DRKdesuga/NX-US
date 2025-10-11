# Nexus — Full-Stack Assistant

### Overview

Nexus is a **full-stack AI assistant** built with **Spring Boot 3.2 (Java 21)** and **Angular 17**. It integrates intelligent services — Spotify, OpenAI GPT, and NLP — into one cohesive platform that demonstrates both backend engineering and modern frontend design.

---

## 🚀 Features

### 🎵 Spotify Integration

* OAuth 2.0 login and callback flow
* Search for tracks and playlists
* Play, pause, next, and previous controls
* Launch playlists by name with fuzzy matching
* REST endpoints secured and documented with Swagger

### 🤖 OpenAI GPT

* REST endpoint (`/gpt/ask`) that forwards user prompts to the OpenAI Chat Completions API
* Dynamic and contextual responses
* DTO-based request/response validation

### 🧠 NLP Engine (Local)

* Built using **DJL (Deep Java Library)** with **PyTorch embeddings**
* Intent classification via cosine similarity
* Slot extraction using regex per intent (music, playlist, GPT)
* Returns structured results: `{ intent, slots, rawText }`

### 🧩 Architecture

* **Layered Design** — controller → service → dto/errors
* **OpenAPI / Swagger UI** — automatically generated documentation
* **WebFlux (WebClient)** for async HTTP requests
* **Lombok & Jackson** for concise code and serialization
* **Docker Compose** setup for backend + frontend deployment

### 💻 Frontend (Angular 17)

* Modern dark-themed UI for interacting with GPT, Spotify, and NLP modules
* Real-time feedback and error handling
* Integrated with backend REST API through `proxy.conf.json`

---

## 🧱 Tech Stack

**Backend:** Java 21, Spring Boot 3.2, Spring WebFlux, DJL, Swagger UI, Maven, Docker
**Frontend:** Angular 17, TypeScript, RxJS, SCSS
**APIs:** Spotify Web API, OpenAI API

---

## 🧩 Project Structure

```
NX/
 ├── backend/                     # Spring Boot backend
 │   ├── src/main/java/com/nexus/backend
 │   │   ├── controller/          # REST controllers (Spotify, GPT, NLP)
 │   │   ├── service/             # Business logic
 │   │   ├── dto/                 # Request & Response models
 │   │   ├── errors/              # Custom exceptions
 │   │   └── config/              # Swagger + WebClient setup
 │   └── resources/application.properties
 │
 ├── nxus-frontend/               # Angular 17 frontend
 │   ├── src/app/                 # Components, services, and models
 │   ├── assets/                  # Static images, demos
 │   └── proxy.conf.json          # API routing for local dev
 │
 └── docker-compose.yml           # Run backend + frontend containers
```

---

## ⚙️ Setup & Run

### 1️⃣ Clone the repository

```bash
git clone https://github.com/DRKdesuga/NX-US.git
cd NX-US
```

### 2️⃣ Configure environment variables

Create a `.env` file (or export system variables):

```bash
SPOTIFY_CLIENT_ID=your_spotify_id
SPOTIFY_CLIENT_SECRET=your_spotify_secret
OPENAI_API_KEY=your_openai_key
REDIRECT_URI=http://localhost:8080/spotify/callback
```

### 3️⃣ Run with Docker Compose

```bash
docker-compose up --build
```

Frontend → [http://localhost:4200](http://localhost:4200)
Backend → [http://localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html)

---

## 🧠 Example API Usage

### 🎧 Play a Spotify track

```bash
POST /spotify/play
{
  "uri": "spotify:track:7ouMYWpwJ422jRcDASZB7P"
}
```

### 💬 GPT Query

```bash
POST /gpt/ask
{
  "prompt": "Write a motivational quote about programming."
}
```

### 🗣 NLP Intent Detection

```bash
POST /nlp
{
  "rawText": "Play my workout playlist"
}
```


## 📚 Documentation

* Swagger UI → `http://localhost:8080/swagger-ui.html`
* OpenAPI JSON → `http://localhost:8080/v3/api-docs`


## 🧠 Future Enhancements

* Refresh token management for Spotify
* Enhanced NLP with transformer-based models
* CI/CD pipeline (GitHub Actions)
* Role-based access control (Keycloak)

---

### 🧾 License

MIT License © 2025 [DRKdesuga](https://github.com/DRKdesuga)

