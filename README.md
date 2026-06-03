# Vocab AI Pro

> **An AI-assisted English learning platform for Vietnamese students.**

*Note: This is a cleaned submission repository for the GitHub Finish-Up-A-Thon Challenge. The production repository remains private for security and privacy reasons. This repository focuses on architecture, presentation, and documentation.*

---

## Overview

Vocab AI Pro is a comprehensive, Vietnamese-first English learning platform. Moving beyond simple isolated vocabulary tools, it connects the learning journey into a continuous loop: discovering vocabulary, practicing via auto-generated quizzes, taking placement tests, receiving detailed IELTS writing feedback, and getting weekly AI-driven performance reviews.

## Links & Demo

*   [Live Demo Video](#) *(Placeholder)*
*   [DEV.to Submission Post](#) *(Placeholder)*
*   [Landing Page Preview](landing/index.html)

## Key Features

*   **Smart Vocabulary Learning:** Extract and analyze English vocabulary from any text or essay.
*   **Adaptive Quizzes & Flashcards:** Automatically generate context-aware quizzes to reinforce vocabulary.
*   **Placement Tests:** Dynamic test generation to assess and evaluate user proficiency.
*   **IELTS Writing Task 2 Feedback:** Advanced RAG (Retrieval-Augmented Generation) and multi-pass AI evaluation pipeline providing detailed, actionable feedback.
*   **Weekly AI Review:** A weekly learning insight feature that currently uses placement test results to suggest what learners should focus on next.
*   **Comprehensive Admin Panel:** Manage question banks, study materials, and ingestion of sample essays.

## Tech Stack

*   **Frontend & Core App:** PHP 8, HTML, CSS, Vanilla JS
*   **Backend Services:** Python (Flask) microservices
*   **Web Server:** Nginx + PHP-FPM on a VPS
*   **Database:** MySQL (Primary Database), Qdrant (Vector Database for RAG)
*   **AI Providers:** OpenRouter API (Gemini/GPT models), Google Generative AI (Embeddings)

## Architecture Summary

Vocab AI Pro strictly separates concerns for security and performance. PHP handles all user authentication, session management, CSRF protection, and UI rendering. The Python Flask microservices handle pure AI logic, embedding extraction, and text generation. PHP securely proxies requests to Python internally, completely hiding the AI logic layer from the frontend.

For more details, see the [Architecture Document](docs/ARCHITECTURE.md).

## Usage Limits & Safeguards

To prevent abuse, the production platform enforces strict rate limits per user:
*   **IELTS Writing Task 2 Evaluation:** 3 attempts / day
*   **Quiz Generation:** 10 requests / day
*   **Take a Test:** 2 attempts / day
*   **Vocabulary Extraction:** 15 requests / day

## Before and After

Vocab AI Pro started as a simple, fragmented vocabulary lookup tool. Thanks to the Finish-Up-A-Thon, it has evolved into a complete, end-to-end learning loop. See the [Before & After Story](docs/BEFORE_AFTER.md) for the full journey.

## Screenshots

*(Placeholder for platform screenshots)*

![Dashboard](screenshots/.gitkeep)
![IELTS Evaluation](screenshots/.gitkeep)
![Weekly Review](screenshots/.gitkeep)

## Documentation

*   [Architecture Details](docs/ARCHITECTURE.md)
*   [Before/After Story](docs/BEFORE_AFTER.md)
*   [Demo Guide](docs/DEMO_GUIDE.md)
*   [Future Roadmap](docs/ROADMAP.md)