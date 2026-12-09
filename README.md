# Secure Java Web Applications: MVC Architecture, Authentication and Authorization

**Course:** Team Project – IT, Vistula University  
**Track:** Basic  
**Combined topics:**  
- **A01** – MVC and Server-Side Java Web Applications
- **A08** – Authentication, Authorization and Secure Web Forms

## Authors and contributions

| Author | Student ID | Assigned topic and contribution |
|---|---:|---|
| Bohdan | 72612 | A08 — authentication, authorization, password storage, sessions, Spring Security, secure forms, CSRF and access-control threats |
| Victor | 72014 | A01 — web request lifecycle, MVC, DispatcherServlet, controllers, service/repository layers, DTOs, validation and persistence architecture |

## Links

- **GitHub repository:** `https://github.com/KitKobry/Secure-Java-Web-Applications`
- **YouTube recording:** `https://youtu.be/7FdLz6jcjB0`
- **Editable PowerPoint:** [presentation.pptx](presentation.pptx)
- **Speaker script (DOCX):** [doc/speaker-script.docx](doc/speaker-script.docx)
- **Speaker script (TXT):** [doc/speaker-script.txt](doc/speaker-script.txt)

## Learning objectives

After watching the presentation, learners should be able to:

1. Explain the browser/server request-response lifecycle.
2. Describe Spring MVC and the Front Controller role of `DispatcherServlet`.
3. Distinguish controller, service, repository, DTO and entity responsibilities.
4. Explain authentication versus authorization.
5. Describe session-based authentication and secure password storage.
6. Explain URL-level and object-level authorization.
7. Describe CSRF protection and secure form handling.
8. Identify common access-control and authentication mistakes.

## Contents

The editable PowerPoint contains 40 slides and complete speaker notes for all 40 slides.

- Slides 1–3: Introduction and learning objectives.
- Slides 4–17: Web foundations, MVC and layered architecture — Victor.
- Slides 18–39: Authentication, authorization, secure forms, integration and conclusion — Bogdan.
- Slide 40: References.

**Recording duration:** `47:08`  
**Recording URL:** `https://youtu.be/7FdLz6jcjB0`

## Materials

- `presentation.pptx` — editable PowerPoint presentation with speaker notes.
- `doc/speaker-script.docx` — narration script for rehearsal and reference.
- `doc/speaker-script.txt` — plain-text narration script.

This is a theoretical presentation for the Basic track. A runnable application is not required for this track. The slides use an illustrative task-management example.

## Technical scope and limitations

The examples explain Spring MVC and Spring Security concepts. Code snippets are educational examples, not a complete production-ready application. Exact APIs and configuration syntax should be checked against the version used by a real project. Security must be enforced on the server; a user interface alone is not an access-control boundary.

## References

1. Spring Framework Reference — DispatcherServlet: https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-servlet.html
2. Spring Security Reference — Servlet Authentication Architecture: https://docs.spring.io/spring-security/reference/7.0/servlet/authentication/architecture.html
3. Spring Security Reference — Authorize HttpServletRequests: https://docs.spring.io/spring-security/reference/servlet/authorization/authorize-http-requests.html
4. Spring Security Reference — Password Storage: https://docs.spring.io/spring-security/reference/features/authentication/password-storage.html
5. Spring Security Reference — CSRF: https://docs.spring.io/spring-security/reference/servlet/exploits/csrf.html
6. OWASP Authentication Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html
7. OWASP Authorization Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html
