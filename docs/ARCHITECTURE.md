# Architecture: Vocab AI Pro

Vocab AI Pro is designed with a strict separation of concerns, ensuring high security, fast UI rendering, and scalable AI processing.

## High-Level Architecture

```text
       [ Users (Browser) ]
               │
               ▼
        [ Nginx (VPS) ]
               │
               ▼
        [ PHP + PHP-FPM ]
        (UI, Auth, Sessions, CSRF, MySQL)
               │
               ├─► [ MySQL Database ] (Users, Question Bank, Progress)
               │
               ▼ (Internal Proxy via cURL)
      [ Python Flask Microservices ]
               │
               ├─► app.py (Vocab extraction & Core)
               ├─► take-test.py (Test generation/eval)
               ├─► quiz-api.py (Context-aware quizzes)
               ├─► essay_extract.py (Essay vocabulary)
               └─► weekly_review.py (Performance analysis)
               │
               ├─► [ Google GenAI API ] (Embeddings)
               ├─► [ Qdrant Vector DB ] (IELTS Anchor Essays)
               └─► [ OpenRouter API ] (Gemini/GPT Core AI logic)
```

## Service Responsibilities

### PHP Layer
The PHP application acts as the gatekeeper and renderer. It is strictly responsible for:
*   User authentication and session management.
*   Cross-Site Request Forgery (CSRF) protection and security validation.
*   UI rendering (Vietnamese-first frontend).
*   Direct interaction with the primary relational database (MySQL).
*   Acting as an internal proxy to the Python services. The frontend *never* communicates directly with the Python AI microservices.

### Python Layer (Microservices)
The Python layer focuses entirely on intensive AI/ML workloads. It does not handle traditional auth or UI.
*   **Vocabulary Analysis:** Contextual extraction of vocabulary and definitions.
*   **Quiz Generation:** Generating relevant flashcards and multiple-choice questions.
*   **Test Generation:** Evaluating placement test responses.
*   **IELTS Feedback:** Handling the complex Multi-pass AI pipeline for essay evaluation.
*   **Weekly Review:** Synthesizing user performance into weekly actionable study plans.

## Key Workflows

### Question Bank Flow
To reduce AI API costs and latency, the system utilizes a MySQL-backed Question Bank.
1. The user requests a quiz on specific vocabulary.
2. PHP queries the `question_bank` table in MySQL.
3. If enough cached questions exist for the requested words, they are returned immediately.
4. **Fallback:** If there is a shortfall, PHP proxies a request to `quiz-api.py` to generate the missing questions on the fly, which are then saved back to the database for future users.

### IELTS Writing Task 2 Evaluation (RAG Pipeline)
Evaluating IELTS essays requires more than a simple prompt. We use a multi-pass Retrieval-Augmented Generation pipeline.
1. **Essay Input:** User submits an essay.
2. **Embedding:** The essay is converted to a vector embedding using Google APIs.
3. **Vector Search:** Qdrant is queried to find similar anchor essays (high and low scoring) to act as references.
4. **Multi-Pass Evaluation:** The OpenRouter AI evaluates the essay across multiple rubrics (Task Response, Coherence, Lexical Resource, Grammar) in separate passes to ensure high accuracy.
5. **Vietnamese Feedback:** The final technical evaluation is translated and formatted into easy-to-understand Vietnamese feedback for the student.
6. **Inline Highlights:** The PHP frontend renders the annotated essay with color-coded `<span>` elements — red for errors, amber for improvements. Desktop shows a CSS hover tooltip; mobile uses a JS-driven floating popup that repositions itself to stay within the viewport.

## Clean Directory Structure (Reference)

```text
/var/www/vocab-ai-pro/
├── html/                  # Web root (Nginx points here)
│   ├── assets/            # CSS, JS, Images
│   ├── services/          # PHP Business Logic
│   ├── repositories/      # PHP Database Access
│   └── *_proxy.php        # Internal proxy scripts
├── python_api/            # Python Microservices
│   ├── app.py
│   ├── quiz-api.py
│   ├── take-test.py
│   ├── essay_extract.py
│   └── weekly_review.py
├── uploads/               # (Ignored in public repo) User files
├── logs/                  # (Ignored in public repo) System logs
└── .env                   # (Ignored in public repo) Secrets
```

## Ongoing 3-Layer Refactor
The system is currently undergoing a refactoring process to strictly enforce a 3-layer architecture in the PHP codebase:
1. **Route Layer:** Handling HTTP requests, validation, and passing data.
2. **Service Layer (Business Logic):** Enforcing rules, rate limits, and communicating with Python.
3. **Data/Helper Layer (Repositories):** Strict, secure SQL interactions and utility functions.