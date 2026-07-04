# Technical Specification & Coordination Guide

## 1. Project Overview
This project is an AI-powered visual learning platform designed to teach complex technical concepts (system design, algorithms, data structures) through a multimodal approach. The core learning experience consists of three synchronized elements:
1. **Video Content**: AI-generated video explanations of technical concepts.
2. **Interactive Diagrams ("Try by Yourself")**: Step-by-step, interactive flow diagrams that visualize the concepts alongside the video. 
3. **Challenge Mode**: A drag-and-drop interactive assessment where users recreate architectures or flows based on provided requirements.

The project is moving from a monolithic playground into a production-ready, three-repository architecture deployed via Docker Compose on a Virtual Machine.

---

## 2. System Architecture

The system is decoupled into three primary repositories/services:

### 2.1. Frontend (Web Client)
* **Tech Stack**: Next.js (React), TailwindCSS, React Flow (with potential GSAP enhancements).
* **Role**: The user-facing application. Responsible for video playback, rendering interactive JSON-driven diagrams, and handling the drag-and-drop challenge interfaces. It ensures design consistency between the generated video styling and the interactive UI elements.

### 2.2. Backend (API & Orchestration)
* **Tech Stack**: Python, FastAPI, PostgreSQL, JWT Auth.
* **Role**: The central nervous system. Manages user authentication, progress tracking, and serves course data. It acts as the intermediary for storing and retrieving AI-generated content (videos and JSON specs).
* **Storage Layer**: 
  * **Relational Data**: PostgreSQL for user profiles, metadata, course catalogs, and progress.
  * **Object Storage**: For storing large video files and potentially large JSON specs. Currently evaluating local MinIO vs. Cloud Blob Storage (e.g., AWS S3) based on VM bandwidth and storage cost constraints.

### 2.3. AI Pipeline (Content Generation)
* **Tech Stack**: Python, LangChain, LangGraph, Video Generation frameworks (Remotion/Revideo).
* **Role**: The content engine. Given a technical topic, this pipeline orchestrates LLMs to generate the script, render the video, and output the highly-structured JSON specifications required by the frontend for the interactive diagrams and challenges.

---

## 3. High-Level Data Flow

The flow of content from generation to user consumption operates as follows:

### Phase 1: Content Generation & Storage
1. The **AI Pipeline** processes a topic and generates three core artifacts:
   * `.mp4` / Video file.
   * `VisualizationSpec` (JSON): The exact node, edge, and step choreography for the "Try by Yourself" interactive diagram.
   * `ChallengeSpec` (JSON): The pre-labeled nodes, valid edges, and rules for the assessment mode.
2. The **Backend API** receives these artifacts (either via automated API upsert from the AI Pipeline or manual admin upload).
3. The Backend stores the video in **Object Storage** and stores the metadata, pointers (URLs), and JSON specs in **PostgreSQL**.

### Phase 2: Content Consumption
1. A user authenticates via the **Frontend** (communicating with the **Backend** via JWT).
2. The user navigates to a specific course module.
3. The **Frontend** requests the module data from the **Backend**.
4. The Backend returns the Object Storage URL for the video, along with the `VisualizationSpec` and `ChallengeSpec` JSON payloads.
5. The **Frontend** renders the UI: streaming the video from Object Storage while passing the JSON specs into the React Flow canvas components.

---

## 4. Team Responsibilities & Boundaries

To ensure smooth coordination and prevent blockers during the hackathon, team roles are strictly defined:

### 🎨 Frontend Team
* **Primary Focus**: UI/UX, diagram rendering, and video/diagram synchronization.
* **Responsibilities**:
  * Build the React Flow interactive canvases based on a strictly agreed-upon JSON schema.
  * Implement the Challenge Mode logic (drag-and-drop validation, node connection rules).
  * Ensure the visual design system (Tailwind classes, node colors) is easily exportable or shared as a reference for the AI team's video pipeline.
  * *Dependency*: Needs dummy/fixture JSON specs early from the AI team to begin UI development.

### ⚙️ Backend Team
* **Primary Focus**: Data persistence, API delivery, and infrastructure.
* **Responsibilities**:
  * Set up the FastAPI server, PostgreSQL schema, and Docker Compose deployment scripts.
  * Implement JWT authentication and basic user/course routes.
  * Handle the integration with Object Storage (MinIO or Cloud) and provide secure URLs to the frontend.
  * *Dependency*: Needs to establish the exact shape of the API responses expected by the Frontend.

### 🧠 AI Team
* **Primary Focus**: LLM orchestration, prompt engineering, and video rendering.
* **Responsibilities**:
  * Maintain the LangChain/LangGraph pipelines.
  * Ensure the LLM reliably outputs valid JSON that exactly matches the schemas required by the Frontend.
  * Generate the final video files using Revideo/Remotion, aligning the visual design as closely as possible with the Frontend's design tokens.
  * *Dependency*: Needs the final JSON schema definitions and design tokens (colors, fonts) from the Frontend team.

---

## 5. Open Architectural Decisions (To Be Finalized)

1. **Object Storage Infrastructure**: Evaluate VM bandwidth and storage costs to finalize the choice between self-hosted MinIO and Managed Cloud Blob Storage (e.g., S3).
2. **Content Ingestion Pipeline**: Decide if the AI Pipeline will automatically push generated content to the Backend via a secure API endpoint, or if content will be downloaded and manually uploaded to the Backend via an Admin Panel / DB script.
3. **Frontend Animation Engine**: Finalize if the interactive diagrams will use standard React Flow state transitions, or if GSAP will be introduced for high-fidelity, timeline-synced animations. (Currently pending a frontend proof-of-concept).
