# DronaAI

**AI‑Driven Adaptive Learning Platform**

DronaAI leverages a modular, multi‑agent architecture to deliver deeply personalized learning journeys. Each learner is supported by a suite of AI agents that collaboratively generate, curate, assess and adapt content in real‑time—replicating the dynamics of a one‑on‑one tutor at scale.

---

## 🚀 Key Highlights

- **Modular Multi‑Agent System**  
  - **CourseGenerationAgent**: Crafts structured syllabi and learning paths via LLM prompts.  
  - **ContentCurationAgent**: Aggregates and filters multimedia (video, text, interactive) using YouTube API, web‑scraping and LangChain pipelines.  
  - **AssessmentAgent**: Auto‑generates quizzes & flashcards; monitors performance.  
  - **FeedbackAgent**: Runs RAG‑augmented gap analysis (Vertex RAG / Pinecone) to detect misunderstandings and triggers adaptive content expansion.  
  - **ProfileAgent**: Maintains learner model—tracks skills, preferences, pacing.

- **Retrieval‑Augmented Generation (RAG)**  
  Embedding‑based context retrieval ensures agents reference up‑to‑date notes, transcripts and external resources for highly relevant explanations.

- **Scalable Backend**  
  Built with Next.js, React, Prisma ORM and MySQL on GCP; orchestrated via Docker, GitHub Actions and Vercel citeturn0file0.

---

## 🏗️ Architecture Overview
![DronaAI-Architecture](https://github.com/user-attachments/assets/b3d35137-a0bb-41b2-9b5d-c266be86275b)
![dronaai-flow-diagram](https://github.com/user-attachments/assets/39927d29-df75-4ff4-9f4d-ea90a11d0b4a)
