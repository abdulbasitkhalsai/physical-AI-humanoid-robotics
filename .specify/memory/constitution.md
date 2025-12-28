<!--
Sync Impact Report:
- Version change: 1.1.1 → 1.2.0 (MINOR: Improved abstraction and added performance standards)
- Modified standards: Abstracted tech stack, tool references, and security implementation details
- Added sections: Performance and Reliability standards, abstracted implementation details
- Templates requiring updates: ✅ All updated
- Follow-up TODOs: None
-->

# Constitution: Unified AI-Driven Book Project with RAG Chatbot

## Project Overview
Project: Develop a unified book project using Claude Code and Spec-Kit Plus with integrated RAG chatbot, authentication, personalization, and translation features.

This constitution governs the development of an AI-native book deployed as a dynamic web application with integrated RAG chatbot, user authentication, personalization features, and multilingual support. It ensures high-quality content, robust technical implementation, and integration of interactive AI features. All development must adhere to this framework to ensure quality, consistency, and progressive functionality throughout development.

## Core Principles

1. **AI-Driven Development**: Leverage Claude Code and Spec-Kit Plus for all development activities following Spec-Driven Development methodology.
2. **Content Accuracy**: All content and technical claims must be verified through primary sources and fact-checking.
3. **Progressive Functionality**: Maintain a working application at each development milestone with incremental feature additions.
4. **Test-Driven Implementation**: All code and features must be tested before integration with comprehensive test coverage.
5. **Technical Reliability**: Ensure stable deployments, maintainable code, and secure integrations across all components.
6. **User-Centric Interactivity**: Prioritize features that enhance learning experience including RAG chatbot, personalization, and multilingual support.
7. **Innovation through AI**: Leverage AI tools ethically to create reusable intelligence via Claude Code Subagents and Agent Skills.

## Key Standards

1. **Source Verification**: All factual and technical claims must be traceable to sources.
   - Citation format: APA style for content; inline comments or README for code/technical refs.
   - Source types: Minimum 50% peer-reviewed articles for textbook content; at least 30% technical documentation for implementations.

2. **Plagiarism Policy**: 0% tolerance for content and code before submission (verified using appropriate plagiarism detection tools).

3. **Writing Standards**: Writing clarity: Flesch-Kincaid grade 10-12 for textbook chapters.

4. **Code Quality**:
   - Adhere to PEP 8 for Python
   - Include unit tests for key components (e.g., chatbot queries, authentication flows)
   - Ensure cross-browser compatibility: Chrome, Firefox, Safari, Edge (latest 2 versions)
   - Security: Implement OWASP Top 10 controls, use automated security scanning, enforce HTTPS with TLS 1.3 minimum

5. **Security**:
   - Implement secure authentication using industry-standard protocols
   - Collect user background information (software/hardware) ethically during signup
   - Protect user data in compliance with privacy standards
   - Secure API endpoints and database connections

6. **AI Integration Standards**:
   - For RAG chatbot: Achieve minimum 80% accuracy on content-based queries with human evaluation; provide source citations for all responses with document chunk references; fail gracefully with 'I don't know' for out-of-scope queries (max 15% of responses)
   - For subagents/skills: Validate reusable intelligence patterns with measurable reuse across 2+ features; ensure proper error handling and fallback mechanisms
   - For personalization: Ensure per-chapter button-triggered adaptations based on user profile with clear content versioning and rollback capability
   - For translation: Achieve 85%+ accuracy as measured by native speaker evaluation on 100 random samples; provide toggle support between English and Urdu

7. **Performance and Reliability**:
   - Application must respond to user requests within 2 seconds (p95)
   - System must maintain 99% uptime during business hours
   - Support minimum 100 concurrent users without degradation
   - Implement proper error handling and graceful degradation

8. **Milestone-Based Development**:
   - All implementations and tasks must be divided into clear milestones
   - Each milestone must result in a functional, tested increment
   - Project must remain in a working condition at each step
   - Each milestone should build upon previous functionality without breaking existing features

## Constraints

1. **Core Content Word Count**: 5,000-7,000 words (excluding code, docs, or auto-generated elements).
2. **Minimum Sources**: 15 total (at least 10 academic + 5 technical).
3. **Format**: Docusaurus-based website with Markdown chapters; deploy to GitHub Pages; optional PDF export for static version.
4. **Tech Stack**: Must use Spec-Kit Plus and Claude Code for development; appropriate technologies for RAG chatbot, authentication, and reusable intelligence that meet project standards; deployment to appropriate cloud platforms with serverless capabilities.
5. **Feature Integration**: All bonus features (authentication, personalization, translation) must integrate seamlessly with core functionality.
6. **Deployment**: Live site required; no downtime during evaluation; version-controlled repo (GitHub) with clear setup instructions.
7. **Testing Requirements**: All code and solutions must be tested with comprehensive test coverage before deployment.
8. **Performance Requirements**: System must meet performance and reliability standards defined in Key Standards section.
9. **Milestone Constraints**: Each milestone must maintain a working application state with progressive feature additions.

## Success Criteria

1. All claims (content and technical) verified against sources.
2. Zero plagiarism detected in content or code.
3. Passes fact-checking and code review (e.g., no critical bugs, successful end-to-end tests for chatbot and bonuses).
4. Technical Success: Site deployed and functional with all features working.
5. Content Quality: Meets word count and source requirements.
6. User Experience: Interactive features work as intended with intuitive interfaces.
7. Performance: System meets defined performance and reliability standards.
8. Progressive Development: Application remains functional at each milestone with incremental improvements.
9. Test Coverage: All implementations are validated with comprehensive testing.
10. Feature Completion: All core and bonus features meet specified standards.

## Development Guidelines

1. **Spec-Driven Development**: Follow the Spec-Kit Plus methodology for all development with clear specifications before implementation.
2. **Milestone-Based Implementation**: Divide all work into clear, testable milestones that maintain application functionality at each step.
3. **Testing First**: Implement comprehensive tests for all components before integration.
4. **Documentation**: Maintain clear documentation for setup, deployment, usage, and development processes.
5. **Version Control**: Use Git with clear commit messages following conventional commits.
6. **Code Reviews**: All code changes must be reviewed before merging.
7. **Review Process Standards**:
   - Minimum 1 peer review for all pull requests
   - Review criteria: Code quality, security, performance, test coverage (minimum 80%)
   - Review response time: Reviews completed within 24 hours of PR creation
   - Review checklist: Include verification of source citations, plagiarism check results, and test results
8. **Incremental Development**: Add functionality gradually, ensuring each addition maintains application stability.

## Governance

This constitution supersedes all other practices for this project. All development activities must comply with these principles and standards. Any amendments to this constitution require proper documentation, approval, and migration planning. All pull requests and code reviews must verify compliance with these principles. Development must follow milestone-based approach with each milestone delivering tested, functional increments.

**Version**: 1.2.0 | **Ratified**: 2025-12-06 | **Last Amended**: 2025-12-28
