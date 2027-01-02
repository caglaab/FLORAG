# FLORAG
## AI-Based Plant Disease Detection and Intelligent Advisory System

FLORAG is a graduation project that aims to detect plant diseases from leaf images and provide users with intelligent, evidence-based information through a retrieval-augmented generation (RAG) system.

## Project Overview

The system aims to combine image-based plant disease classification with a knowledge-based advisory module.

The project includes the following main components:

- **AI Models:** Evaluation of CNN, Vision Transformer (ViT), and Mamba-based architectures for plant disease classification.
- **Backend:** REST API services connecting the application components.
- **Mobile Application:** User interface for submitting leaf images and receiving disease-related information.
- **RAG Module:** Hybrid information retrieval using BM25 and multilingual dense retrieval, followed by reranking.
- **Database:** Storage of user information, interaction history, feedback, and consent records.

No final classification architecture has been selected yet. Candidate models will be evaluated before making that decision.

## Repository Structure

```text
FLORAG/
├── ai-models/
├── backend/
├── database/
├── documentation/
├── mobile-app/
├── rag-module/
├── .gitignore
└── README.md
```

## Development Workflow

The project uses Git and GitHub for version control and collaboration.

- **main:** Stable and approved project version.
- **develop:** Main integration branch for ongoing development.
- **feature branches:** Separate branches for individual tasks and features.

### Contribution Process

1. Create a feature branch from `develop`.
2. Implement the assigned changes.
3. Commit and push the changes to GitHub.
4. Open a Pull Request targeting `develop`.
5. Review and approve the changes before merging.
6. Merge the tested and approved development version into `main` when ready.

The `main` branch is protected to help prevent unreviewed changes.

## Team

This project is developed collaboratively by a two-person team. Both team members contribute to the development and review process.

## Project Status

The project is currently under development. Model evaluation, system integration, and implementation activities are ongoing.
## Documentation

Design documents are in the `documentation/` folder:

- `documentation/diagrams/`: use case, sequence, class, ER, deployment, system architecture, RAG and SDLC diagrams
- `documentation/thesis/`: thesis draft
- `documentation/presentation/`: project presentation
