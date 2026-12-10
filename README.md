# AI-Powered Incident Management System

## Overview

An AI-powered incident management application designed to assist software engineers in investigating application errors, analyzing incident logs, and identifying possible root causes.

The project demonstrates the integration of artificial intelligence into modern software engineering practices, including requirement analysis, system design, backend development, automated testing, and CI/CD.

## Project Objectives

- Reduce the manual effort required for initial incident investigation.
- Provide AI-generated root cause hypotheses and investigation recommendations.
- Maintain traceable incident and analysis history.
- Demonstrate responsible AI-assisted software engineering practices.

## Planned Features

- Incident creation and management
- AI-powered error log analysis
- Incident classification and severity suggestions
- Root cause hypotheses
- Investigation recommendations
- Analysis history
- Incident dashboard
- Automated testing and CI pipeline

## Technology Stack

- Backend: Java, Spring Boot
- AI Integration: Spring AI and LLM API
- Frontend: React.js
- Database: PostgreSQL
- Testing: JUnit 5, Mockito
- Containerization: Docker
- CI/CD: GitHub Actions

## AI Safety

AI-generated recommendations are advisory and require human verification. The application will use synthetic incident logs and will not execute production remediation actions.

Sensitive information must be removed before sending logs to an AI provider.

## Project Documentation

- [Requirements](docs/requirements.md)
- [User Stories](docs/user-stories.md)
- [Assumptions and Decisions](docs/assumptions.md)
- [AI Usage Log](docs/ai-usage-log.md)
- [Prompt Library](prompts/)

## Development Roadmap

- [x] Project planning and requirement definition
- [ ] System architecture and API design
- [ ] Backend implementation
- [ ] AI integration
- [ ] Automated testing and AI evaluation
- [ ] Docker and CI pipeline
- [ ] Frontend dashboard and final demonstration

## Project Status

In development — currently in the planning and requirement analysis phase.
