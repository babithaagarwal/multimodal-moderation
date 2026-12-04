# Multimodal Moderation

An AI content-moderation application that classifies text, image, and audio content, flags policy violations with human-readable rationales, and routes uncertain cases to human review.

## Architecture
- **Frontend:** Gradio interface for submitting content and reviewing flagged items
- **Backend:** FastAPI service orchestrating model calls and policy checks
- **Observability:** Phoenix tracing for every moderation decision

## Why I built it
Production AI systems need more than a label — they need an explanation a human reviewer can trust. This project focuses on rationale-first moderation: every flag ships with the reasoning behind it.

*Code and run evidence are being added.*
