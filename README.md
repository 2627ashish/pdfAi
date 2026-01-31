AI-Powered Document Analyzer (PDF Q&A System)

This project is a full-stack AI-powered document analyzer that allows users to:

Upload PDF documents

Extract text from PDFs

Chunk and store document content

Ask questions based on uploaded documents

Receive answers using contextual retrieval (RAG-style)

The system is built using Spring Boot (Backend) and React + Vite (Frontend).

Architecture Overview
React Frontend
     |
     | HTTP (REST API)
     ↓
Spring Boot Backend
     |
     | PDF Text Extraction
     | Chunking & Mock Embeddings
     | PostgreSQL Storage


Mock embeddings are used to avoid external API dependency and quota issues.

Tech Stack
Backend

Java 21

Spring Boot

Spring Web (REST APIs)

Spring Data JPA

PostgreSQL

Apache PDFBox (PDF text extraction)

LangChain4j (TextSegment abstraction – mock embeddings)

Frontend

React (Vite)

Axios

HTML / CSS / JavaScript

Project Structure
Backend
backend/
├── controller/
│   ├── UploadController.java
│   └── ChatController.java
├── service/
│   ├── FileStorageService.java
│   ├── PdfExtractionService.java
│   ├── EmbeddingService.java
│   └── ChatService.java
├── model/
│   └── UploadedFile.java
├── repository/
│   └── UploadedFileRepository.java
└── WebappApplication.java

Frontend
frontend/
├── src/
│   ├── api.js
│   ├── App.jsx
│   └── main.jsx
├── index.html
└── package.json

Backend Setup
Prerequisites

Java 21

PostgreSQL

Maven

Database Setup

Create a database:

CREATE DATABASE pdfapp;


Update application.properties:

spring.datasource.url=jdbc:postgresql://localhost:5432/pdfapp
spring.datasource.username=postgres
spring.datasource.password=your_password
spring.jpa.hibernate.ddl-auto=update
app.storage.path=uploads

Run Backend
mvn spring-boot:run


Backend runs at:

http://localhost:8080

Frontend Setup
Prerequisites

Node.js (v18+ recommended)

npm

Install Dependencies
cd frontend
npm install

Start Frontend
npm run dev


Frontend runs at:

http://localhost:5173

API Endpoints
Upload PDF
POST /api/upload
Content-Type: multipart/form-data

Ask Question
POST /api/chat
{
  "question": "What is this document about?"
}

How Q&A Works

PDF is uploaded

Text is extracted

Text is chunked into segments

Segments are stored in memory (mock embeddings)

User asks a question

Relevant chunks are matched using keyword similarity

Answer is generated using contextual prompt

🚀 Features

PDF Upload & Storage

Text Extraction

Chunking & Retrieval

AI-style Question Answering

Clean REST API

Simple React UI
