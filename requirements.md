# VidyaBot — Requirements Document

## Project Overview

**Project Name:** VidyaBot — Multilingual AI Tutor for Rural Students  
**Track:** AI for Learning & Developer Productivity  
**Hackathon:** AI for Bharat Hackathon  
**Team:** Furqan Mohammed  
**Target AWS Services:** Amazon Bedrock (Claude / Titan), Amazon Polly, Amazon Translate, AWS Lambda, Amazon S3

---

## 1. Problem Statement

Over **500 million students** in India rely on government school education, yet face a critical gap in access to quality tutoring. Students in Tier-2/3 cities and rural areas:

- Cannot afford private tuition (avg ₹2,000–₹5,000/month)
- Have teachers burdened with 60+ students per class
- Study NCERT textbooks but lack personalized doubt resolution
- Prefer communicating in Hindi, Telugu, Tamil, Bengali, or Marathi — not English

The result: rote learning without conceptual understanding, low retention, and poor outcomes in board exams and competitive tests.

---

## 2. Proposed Solution

**VidyaBot** is an AI-powered multilingual chatbot tutor that:

- Answers student questions about NCERT curriculum (Classes 6–12) in regional Indian languages
- Explains concepts in simple, age-appropriate language with relatable Indian examples
- Supports both text and voice interaction
- Works on low-end Android smartphones and low-bandwidth networks
- Is completely free for students

---

## 3. Functional Requirements

### FR-01: Language Support

- Must support at minimum: Hindi, English, Telugu, Tamil, Kannada, Marathi, Bengali
- Language detection should be automatic (no manual selection required)
- Responses must be generated in the same language as the query
- Voice input must support all supported languages

### FR-02: Curriculum Coverage

- Must cover NCERT textbooks for Classes 6 to 12
- Subjects: Mathematics, Science (Physics, Chemistry, Biology), Social Studies, History, Geography, Economics
- VidyaBot must provide chapter-aware explanations (e.g., "Explain Chapter 3 of Class 9 Science")
- Must generate topic summaries, concept explanations, and solved examples

### FR-03: Conversational AI

- Multi-turn conversation support (students can ask follow-up questions)
- Context retention within a session (minimum 10 conversational turns)
- Responses must be appropriate for age groups (Class 6–8 vs Class 9–12)
- Must handle vague questions gracefully with clarifying prompts

### FR-04: Voice Interface

- Support voice-to-text input in regional languages
- Text-to-speech output for students with reading difficulties or low literacy
- Voice responses should be natural and slow enough for learning contexts

### FR-05: Practice & Assessment

- Generate 3–5 practice questions after explaining a concept
- Provide hints (not direct answers) when a student is stuck
- Offer MCQ-format quick quizzes per topic

### FR-06: Accessibility & Device Support

- Must function on Android smartphones running Android 8.0 or higher
- Must work on 2G/3G networks (optimize for low bandwidth)
- Offline mode for cached frequently-asked topics
- Simple, icon-heavy UI for low-digital-literacy users

### FR-07: Safety & Content Moderation

- All responses must be age-appropriate and safe for minors
- No external links or content outside educational scope
- Content guardrails to prevent misuse

---

## 4. Non-Functional Requirements

| ID | Category | Requirement |
|----|----------|-------------|
| NFR-01 | Performance | API response time < 4 seconds on 3G networks |
| NFR-02 | Availability | 99.5% uptime during peak school hours (6 AM – 10 PM IST) |
| NFR-03 | Scalability | System must handle 10,000 concurrent users without degradation |
| NFR-04 | Security | No personally identifiable information (PII) stored for minor users |
| NFR-05 | Cost | Operational cost < ₹1 per student session using AWS free tier + Bedrock pricing |
| NFR-06 | Compliance | Compliant with India's DPDP Act 2023 (Digital Personal Data Protection) |
| NFR-07 | Latency | Voice-to-text processing < 2 seconds |

---

## 5. User Stories

### Student (Primary User)

- *"As a Class 9 student in rural Telangana, I want to ask questions about photosynthesis in Telugu so I can understand without relying on my English textbook."*
- *"As a Class 12 student preparing for JEE, I want VidyaBot to give me practice problems on integration with step-by-step solutions."*
- *"As a student with low literacy, I want to speak my question aloud and hear the answer so I don't struggle with reading."*

### Teacher (Secondary User)

- *"As a government school teacher, I want to recommend VidyaBot to my students so they can get after-school support I cannot provide."*

---

## 6. Technical Architecture

### 6.1 High-Level Components

```
Student Device (Android App / WhatsApp Bot)
         ↓
AWS API Gateway
         ↓
AWS Lambda (Orchestration Layer)
├── Amazon Bedrock (Claude / Titan) ← Core AI reasoning & explanation
├── Amazon Translate ← Language detection & translation
├── Amazon Polly ← Text-to-speech output
└── Amazon S3 ← NCERT content embeddings cache
```

### 6.2 Technology Stack

| Layer | Technology |
|-------|------------|
| Frontend | React Native (Android), WhatsApp Business API |
| Backend | AWS Lambda (Python 3.11) |
| AI Model | Amazon Bedrock — Claude 3 Haiku (fast, cost-effective) |
| Translation | Amazon Translate |
| Voice | Amazon Polly (Neural TTS) + Amazon Transcribe |
| Storage | Amazon S3 + Amazon DynamoDB (session management) |
| Infrastructure | AWS CDK (Infrastructure as Code) |

### 6.3 Data Flow

1. Student sends text or voice message
2. Amazon Transcribe converts voice to text (if voice input)
3. Amazon Translate detects language
4. Lambda constructs a prompt with NCERT curriculum context
5. Amazon Bedrock generates educational explanation
6. Amazon Translate formats response in student's language
7. Amazon Polly converts to voice (optional)
8. Response delivered to student

---

## 7. Constraints & Assumptions

- Initial launch targets Hindi and Telugu only; other languages added in Phase 2
- NCERT content is publicly available and will be chunked and stored as embeddings in S3
- Internet connectivity of at least 2G is assumed at student location
- Students are assumed to be aged 11–18 (Classes 6–12)
- No login required; sessions are anonymous by default

---

## 8. Success Metrics

| Metric | Target (3 months post-launch) |
|--------|-------------------------------|
| Active Users | 10,000 students |
| Daily Sessions | 25,000 sessions/day |
| Language Coverage | 5 Indian languages |
| Avg Session Duration | > 8 minutes |
| Student Satisfaction Score | > 4.2 / 5.0 |
| Concept Comprehension Rate (quiz) | > 70% correct after explanation |

---

## 9. Out of Scope (v1.0)

- Live video tutoring
- Parent/teacher dashboards
- Performance tracking across sessions
- Integration with school management systems
- iOS application

---

## 10. Future Roadmap

- **Phase 2:** Add Kannada, Marathi, Bengali, Gujarati support
- **Phase 3:** Integrate with DIKSHA (Government of India's e-learning platform)
- **Phase 4:** Adaptive learning paths based on student performance
- **Phase 5:** Offline-first mode with on-device small language model (SLM)
