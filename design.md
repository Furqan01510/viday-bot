# VidyaBot — Design Document

## Project Overview

**Project Name:** VidyaBot — Multilingual AI Tutor for Rural Students  
**Version:** 1.0  
**Date:** February 15, 2025  
**Author:** Furqan Mohammed

---

## 1. System Architecture

### 1.1 Architecture Overview

VidyaBot follows a **serverless microservices architecture** on AWS, optimized for cost efficiency, scalability, and low-latency delivery across India's diverse network conditions.

```
┌─────────────────────────────────────────────────────────┐
│                    CLIENT LAYER                          │
│   Android App (React Native) │ WhatsApp Bot Interface   │
└──────────────────────┬──────────────────────────────────┘
                       │ HTTPS / WebSocket
┌──────────────────────▼──────────────────────────────────┐
│              AWS API GATEWAY (REST + WebSocket)          │
└──────────────────────┬──────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────┐
│           AWS LAMBDA — ORCHESTRATION LAYER               │
│  ┌──────────────┐  ┌──────────────┐  ┌───────────────┐  │
│  │ Voice Handler│  │Chat Handler  │  │Quiz Generator │  │
│  └──────┬───────┘  └──────┬───────┘  └───────┬───────┘  │
└─────────┼────────────────┼───────────────────┼──────────┘
          │                │                   │
┌─────────▼────────────────▼───────────────────▼──────────┐
│                   AI SERVICES LAYER                       │
│  ┌──────────────────────────────────────────────────┐    │
│  │  Amazon Bedrock (Claude 3 Haiku)                 │    │
│  │  Core reasoning, explanation, quiz generation    │    │
│  └──────────────────────────────────────────────────┘    │
│  ┌──────────────┐  ┌────────────┐  ┌──────────────────┐  │
│  │Amazon Polly  │  │  Amazon    │  │Amazon Transcribe │  │
│  │(TTS Voice)   │  │ Translate  │  │(Voice-to-Text)   │  │
│  └──────────────┘  └────────────┘  └──────────────────┘  │
└──────────────────────────────────────────────────────────┘
                       │
┌─────────▼──────────────────────────────────────────────┐
│                    DATA LAYER                            │
│  ┌──────────────────┐  ┌─────────────────────────────┐  │
│  │  Amazon S3       │  │  Amazon DynamoDB            │  │
│  │  (NCERT Content  │  │  (Session State,            │  │
│  │   Embeddings)    │  │   Conversation History)     │  │
│  └──────────────────┘  └─────────────────────────────┘  │
└────────────────────────────────────────────────────────┘
```

---

## 2. Component Design

### 2.1 Frontend — Android Application

**Framework:** React Native  
**Target:** Android 8.0+ (API Level 26+)

#### Screen Structure

```
App
├── SplashScreen
├── LanguageSelectScreen (first-time only)
├── HomeScreen
│   ├── SubjectSelector (Math, Science, Social, etc.)
│   ├── ClassSelector (6–12)
│   └── QuickTopicSuggestions
├── ChatScreen
│   ├── MessageList (with typing indicators)
│   ├── VoiceInputButton
│   ├── TextInputBar
│   └── QuizCard (inline within chat)
└── OfflineCacheScreen (pre-downloaded topics)
```

#### Key UI Components

| Component | Description |
|-----------|-------------|
| `LanguagePill` | Displays active language; tap to switch |
| `MessageBubble` | Student (right, blue) / VidyaBot (left, saffron-white) |
| `VoiceRecordButton` | Hold-to-speak, animated pulse on recording |
| `QuizCard` | Inline MCQ card with 4 options, hint button |
| `TopicChip` | Quick tap shortcuts for common topics |

#### Design Principles

- **Large text (min 16sp)** for rural users on small screens
- **Icon-first navigation** (minimize text dependency)
- **Saffron (#FF9933) + Navy (#000080) + White** — inspired by Indian flag
- Minimum tap target size: 48dp (WCAG 2.1 AA)

---

### 2.2 Backend — Lambda Functions

#### Function: `chat-handler`

**Trigger:** API Gateway POST /chat  
**Runtime:** Python 3.11  
**Timeout:** 30 seconds  
**Memory:** 512 MB

**Responsibility:** Core conversation processing

```python
# Pseudocode — chat-handler
def handler(event, context):
    # 1. Parse student message + session_id
    message, session_id, lang_hint = parse_request(event)
    
    # 2. Detect language
    detected_lang = translate_client.detect_language(message)
    
    # 3. Retrieve conversation history from DynamoDB
    history = dynamodb.get_session(session_id)
    
    # 4. Retrieve relevant NCERT context from S3
    ncert_context = retrieve_ncert_context(message)
    
    # 5. Build system prompt for Bedrock
    system_prompt = build_educational_prompt(
        language=detected_lang,
        student_grade=history.grade,
        ncert_context=ncert_context
    )
    
    # 6. Call Amazon Bedrock (Claude 3 Haiku)
    response = bedrock.invoke_model(
        model="anthropic.claude-3-haiku",
        system=system_prompt,
        messages=history.turns + [{"role": "user", "content": message}]
    )
    
    # 7. Update session history
    dynamodb.update_session(session_id, message, response)
    
    # 8. Return structured response
    return {"text": response, "language": detected_lang}
```

#### Function: `voice-handler`

**Trigger:** API Gateway POST /voice  
**Runtime:** Python 3.11

```python
def handler(event, context):
    audio_data = base64.decode(event['audio'])
    
    # Transcribe voice to text
    text = transcribe.start_streaming_transcription(
        audio=audio_data,
        language_code=event.get('lang_hint', 'hi-IN')
    )
    
    # Get text response from chat-handler
    text_response = chat_handler.invoke(text, event['session_id'])
    
    # Convert response to speech (Amazon Polly)
    audio_response = polly.synthesize_speech(
        Text=text_response,
        VoiceId=VOICE_MAP[detected_lang],  # e.g., "Aditi" for Hindi
        Engine="neural"
    )
    
    return {"audio": base64.encode(audio_response), "text": text_response}
```

#### Function: `quiz-generator`

**Trigger:** API Gateway POST /quiz  
**Runtime:** Python 3.11

Generates 3–5 MCQ questions on a topic using Bedrock, ensuring pedagogically sound distractor options.

---

### 2.3 AI Prompt Design

#### System Prompt Template

```
You are VidyaBot, a friendly and patient AI tutor for Indian school students (Classes 6–12), following the NCERT curriculum.

RULES:
1. Always respond in {LANGUAGE}. Use simple, clear language appropriate for a Class {GRADE} student.
2. Use Indian examples, places, and contexts (e.g., use rupees ₹, refer to Indian cities, use Indian names).
3. Break down complex concepts into small steps.
4. After explaining a concept, offer to generate practice questions.
5. If asked something off-topic, gently redirect: "Let's focus on your studies! Ask me anything from your textbook."
6. Never give direct answers to exam questions — give hints instead.
7. Use analogies from everyday Indian life (cricket, dosas, trains, monsoon).
8. Keep responses under 200 words unless the student asks for more detail.

NCERT CONTEXT:
{NCERT_CONTEXT}

CONVERSATION HISTORY:
{HISTORY}
```

#### Language-to-Polly Voice Mapping

| Language | Polly Voice | Engine |
|----------|-------------|--------|
| Hindi | Aditi | Neural |
| Telugu | (Amazon Translate → Hindi TTS) | Neural |
| Tamil | (Amazon Translate → Tamil TTS) | Standard |
| English (IN) | Kajal | Neural |
| Bengali | (Amazon Translate → Bengali TTS) | Standard |

---

### 2.4 Data Design

#### DynamoDB: `vidyabot-sessions` Table

| Attribute | Type | Description |
|-----------|------|-------------|
| `session_id` | String (PK) | UUID, generated client-side |
| `created_at` | String (SK) | ISO timestamp |
| `language` | String | Detected language code (hi, te, ta, en) |
| `grade` | Number | Class 6–12 |
| `subject` | String | Math, Science, etc. |
| `turns` | List | Array of {role, content} message objects |
| `ttl` | Number | Session expiry — 24 hours from last activity |

**Privacy Note:** No student name, phone, or identifying information is stored. Session IDs are ephemeral.

#### S3: NCERT Content Store

```
s3://vidyabot-ncert-content/
├── class6/
│   ├── science/
│   │   ├── chapter01_food_where_does_it_come_from.json
│   │   └── chapter02_components_of_food.json
│   └── math/
├── class9/
│   ├── science/
│   └── math/
└── class12/
    ├── physics/
    ├── chemistry/
    └── biology/
```

Each `.json` file contains:

```json
{
  "chapter": "Photosynthesis",
  "class": 9,
  "subject": "Biology",
  "key_concepts": ["chlorophyll", "light reaction", "dark reaction"],
  "summary": "...",
  "examples": ["..."],
  "common_mistakes": ["..."],
  "embeddings": [0.123, 0.456, ...]
}
```

---

## 3. API Design

### 3.1 Chat Endpoint

**POST** `/v1/chat`

```json
Request:
{
  "session_id": "uuid-v4",
  "message": "फोटोसिंथेसिस क्या होती है?",
  "grade": 9,
  "subject": "science",
  "language": "hi"
}

Response:
{
  "response": "फोटोसिंथेसिस वो प्रक्रिया है जिसमें पौधे सूर्य के प्रकाश...",
  "language_detected": "hi",
  "suggested_followups": ["What is chlorophyll?", "Practice questions?"],
  "session_id": "uuid-v4"
}
```

**HTTP Status Codes:**
- `200` — Success
- `400` — Invalid request (missing session_id or message)
- `429` — Rate limit exceeded (max 60 requests/minute per session)
- `503` — Bedrock service unavailable

### 3.2 Voice Endpoint

**POST** `/v1/voice`

```json
Request:
{
  "session_id": "uuid-v4",
  "audio": "<base64-encoded-audio>",
  "format": "mp3",
  "grade": 9,
  "return_audio": true
}

Response:
{
  "transcript": "What is photosynthesis?",
  "text_response": "Photosynthesis is the process...",
  "audio_response": "<base64-encoded-mp3>",
  "language_detected": "en"
}
```

### 3.3 Quiz Endpoint

**POST** `/v1/quiz`

```json
Request:
{
  "topic": "Photosynthesis",
  "grade": 9,
  "subject": "biology",
  "language": "hi",
  "count": 3
}

Response:
{
  "questions": [
    {
      "id": 1,
      "question": "कौन सा रंगद्रव्य प्रकाश संश्लेषण में मदद करता है?",
      "options": ["हीमोग्लोबिन", "क्लोरोफिल", "मेलेनिन", "कैरोटीन"],
      "correct_index": 1,
      "hint": "यह हरे रंग का होता है और पत्तियों में पाया जाता है।"
    }
  ]
}
```

---

## 4. Deployment Architecture

### 4.1 AWS Infrastructure (CDK)

```
Region: ap-south-1 (Mumbai) — closest to India, lowest latency
Multi-AZ: Yes (Lambda auto-managed)

API Gateway
├── Usage Plan: 1000 req/day free tier per user
└── Throttle: 100 req/sec burst, 50 req/sec steady

Lambda
├── chat-handler: 512MB, 30s timeout, reserved concurrency: 500
├── voice-handler: 1024MB, 60s timeout, reserved concurrency: 100
└── quiz-generator: 256MB, 15s timeout, reserved concurrency: 200

Amazon Bedrock
└── Model: anthropic.claude-3-haiku-20240307-v1:0
└── Region: us-east-1 (Bedrock availability)

DynamoDB
└── On-demand capacity (auto-scales, pay per request)
└── TTL enabled: 86400 seconds (24 hours)

S3
└── vidyabot-ncert-content (private, Lambda IAM access only)
└── vidyabot-audio-cache (pre-generated Polly audio for common responses)
```

### 4.2 Cost Estimate (per 10,000 daily active users)

| Service | Usage | Est. Monthly Cost |
|---------|-------|-------------------|
| Amazon Bedrock (Claude Haiku) | 10M tokens/day | ~$18/month |
| AWS Lambda | 300K invocations/day | ~$5/month |
| Amazon Translate | 50M chars/month | ~$50/month |
| Amazon Polly (Neural) | 2M chars/month | ~$32/month |
| DynamoDB | On-demand | ~$10/month |
| API Gateway | 9M requests/month | ~$32/month |
| **Total** | | **~$147/month** |

**Per student cost: ~₹1.2/month** — highly affordable for NGO or government adoption.

---

## 5. Security Design

### 5.1 Authentication & Authorization

- No user login required (anonymous sessions)
- API Gateway with API Key for abuse prevention
- AWS WAF rules: block suspicious IPs, rate-limit by IP

### 5.2 Data Privacy

- GDPR + India DPDP Act 2023 compliant
- No PII collected (no names, phone numbers, email IDs)
- Session data auto-deleted after 24 hours (DynamoDB TTL)
- All data stored in `ap-south-1` (India data residency)

### 5.3 Content Safety

- Amazon Bedrock's built-in content moderation
- Prompt engineering guardrails (educational scope only)
- Lambda pre-processing filter for unsafe keywords

---

## 6. Key Design Decisions

| Decision | Options Considered | Choice | Rationale |
|----------|-------------------|--------|-----------|
| AI Model | GPT-4, Gemini, Claude Haiku | Claude Haiku (Bedrock) | Low cost, fast, AWS-native, good multilingual support |
| Frontend | Native Android, Flutter, React Native | React Native | Cross-platform future-proofing, JavaScript ecosystem |
| Translation | Amazon Translate, Google Translate | Amazon Translate | AWS-native, NCERT terminology fine-tuning possible |
| Voice | Google Speech, AWS Transcribe | Amazon Transcribe | Better Hindi support, AWS-native |
| DB | RDS, DynamoDB, MongoDB Atlas | DynamoDB | Serverless, auto-scaling, low latency in India region |
| Session Storage | Redis, DynamoDB | DynamoDB | No infra to manage, TTL built-in, cost-effective |

---

## 7. Scalability & Performance

### Response Time Budget (Target: < 4s on 3G)

| Step | Expected Time |
|------|--------------|
| API Gateway routing | 50ms |
| Language detection (Translate) | 200ms |
| DynamoDB session read | 10ms |
| Bedrock inference (Claude Haiku) | 1,500ms |
| Translate output | 200ms |
| API Gateway response | 50ms |
| Network (3G India) | 1,500ms |
| **Total** | **~3,510ms ✅** |

### Scaling Strategy

- Lambda concurrency scales automatically up to 1,000 concurrent executions
- DynamoDB on-demand handles traffic spikes (exam season, board results period)
- S3-cached NCERT content avoids repeated retrieval (pre-embedded per chapter)
- CloudFront CDN for Android app distribution across India

---

## 8. Testing Strategy

| Test Type | Tool | Coverage Target |
|-----------|------|-----------------|
| Unit Tests | pytest | 80% Lambda coverage |
| Integration Tests | AWS SAM local | All API endpoints |
| Language Tests | Custom test suite | All 7 supported languages |
| Load Tests | Apache JMeter | 10,000 concurrent users |
| Content Safety Tests | Bedrock eval | 99% safe response rate |
| Accessibility Tests | Manual + Axe | WCAG 2.1 AA |

---

## 9. Monitoring & Observability

- **AWS CloudWatch:** Lambda metrics, Bedrock latency, API Gateway 4xx/5xx rates
- **Custom Dashboard:** Daily active users, sessions per language, avg response time
- **Alerts:** Page on-call if Bedrock error rate > 1% or p95 latency > 5s
- **User Feedback:** Thumbs up/down after each VidyaBot response → logged to DynamoDB

---

## 10. Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Bedrock rate limits during exams | Medium | High | Pre-warm Lambda, use provisioned concurrency |
| Amazon Translate accuracy for regional languages | Medium | Medium | Post-process with language-specific review; community feedback loop |
| Low-bandwidth connectivity drops | High | Medium | Retry logic + offline cached responses for top 100 topics |
| Students misusing for homework cheating | Medium | Medium | Prompt design: hints only, not direct answers |
| NCERT copyright for content storage | Low | High | Use only publicly released PDFs; transform into summaries/embeddings |
