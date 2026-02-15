# System Design – Sahaay AI

---

## 1. Architecture Overview

Sahaay AI follows a scalable, full-stack, modular architecture.

Client (Web / Mobile Browser)
        ↓
Frontend (React + TypeScript)
        ↓
API Gateway
        ↓
Backend Services (Node.js / Express)
        ↓
AI Service Layer
        ↓
Database Layer
        ↓
Analytics Engine

---

## 2. High-Level Architecture

### 2.1 Presentation Layer

- React 19
- TypeScript
- Tailwind CSS
- Multilingual UI Engine
- Voice Interface
- Lite Mode Logic
- Accessibility CSS Triggers

Responsibilities:
- User interaction
- Voice capture
- API calls
- State management
- UI rendering

---

## 3. Backend Architecture

### 3.1 API Layer

RESTful Endpoints:

POST   /api/chat  
POST   /api/voice  
POST   /api/eligibility  
GET    /api/schemes  
GET    /api/schemes/:id  
POST   /api/admin/login  
POST   /api/admin/schemes  
PUT    /api/admin/schemes/:id  
DELETE /api/admin/schemes/:id  

---

### 3.2 Service Layer

Modules:

- Authentication Service (JWT-based)
- Scheme Recommendation Engine
- Eligibility Processing Service
- AI Integration Service
- Analytics Service
- Localization Service

---

### 3.3 AI Integration Layer

Responsible for:

- Sending prompts to Gemini API
- Parsing structured JSON responses
- Handling streaming audio
- Intent classification
- Response validation

Voice Mode Flow:

User → Web Audio API → PCM Conversion → Gemini Native Audio → AI Response → Audio Playback

---

## 4. Database Design

### 4.1 Core Collections / Tables

Users
- user_id
- name
- language
- demographic_info
- bookmarks

Schemes
- scheme_id
- title
- category
- eligibility_criteria
- benefits
- application_steps
- required_documents

Interactions
- interaction_id
- user_id
- query
- response
- timestamp

Admins
- admin_id
- role
- credentials

---

## 5. AI Recommendation Engine

Uses:

- User demographic data
- Intent recognition
- Keyword extraction
- Structured eligibility mapping
- Confidence scoring

Output:
- Ranked scheme list
- Personalized suggestions

---

## 6. Analytics Engine

Built with:

- Recharts (Frontend)
- Aggregated backend metrics

Provides:

- Regional usage heatmaps
- Popular scheme trends
- Demographic demand patterns
- Voice vs Text usage statistics

---

## 7. Security Design

- JWT Authentication
- Role-Based Access Control (RBAC)
- HTTPS encryption
- API key protection
- Input validation & sanitization
- Rate limiting

---

## 8. Scalability Strategy

- Microservice-ready architecture
- Docker containerization
- Horizontal scaling via load balancer
- CDN for frontend
- Stateless backend services

---

## 9. Performance Optimization

- Caching frequently accessed schemes
- Lazy loading UI components
- Lite Mode rendering
- Efficient audio buffering
- Optimized API calls

---

## 10. Deployment Model

- Frontend hosted on CDN
- Backend on Cloud VM / Serverless
- Database on managed cloud service
- CI/CD pipeline ready

---

## 11. Future Expansion

- WhatsApp chatbot integration
- IVR system for non-smartphone users
- PWA offline caching
- Aadhaar / DigiLocker integration
- Government API integration
- AI-driven document auto-fill

---

## 12. Competitive Advantage

Sahaay AI is not just a chatbot —  
it is a scalable civic AI infrastructure designed for inclusion, accessibility, and governance intelligence.
