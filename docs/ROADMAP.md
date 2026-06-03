# Future Roadmap

While the Finish-Up-A-Thon allowed us to connect our fragmented tools into a unified learning loop, Vocab AI Pro is still actively evolving. Here is our roadmap for the future:

## 1. Architectural Polish
*   **Deepen the 3-Layer Refactor:** Continue refactoring legacy PHP files into the strict Route, Service (Business Logic), and Repository (Data) layer pattern.
*   **Cleaner Public Demo Environment:** Set up a permanent, sanitized staging environment to allow public testing without risking the production database or hitting aggressive rate limits.

## 2. Feature Enhancements
*   **Advanced Study Material Recommendations:** Improve the AI's ability to recommend highly specific articles and reading materials based on the exact vocabulary a user struggled with in their weekly review.
*   **Improved IELTS Feedback Formatting:** Enhance the UI rendering of the RAG pipeline output, perhaps adding inline highlighting for grammar corrections directly on the submitted essay text.
*   **Admin Dashboard Upgrades:** Add better analytics and visualization tools within the admin panel to track overall user engagement and question bank coverage.

## 3. DevOps & Observability
*   **Better Observability for Python Services:** Implement structured logging and application performance monitoring (APM) for the Flask microservices to better track prompt latency and token usage.
*   **Public-Ready Documentation:** Expand this submission repository into a fully open-source-ready guide, abstracting away proprietary prompts so the core mechanics can be shared with the community.