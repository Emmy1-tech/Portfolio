# Emmy1-Tech — Developer Portfolio

A responsive, static portfolio website for showcasing software projects, technical learning, and development progress.

**Live site:** https://emmy1-tech.github.io/Portfolio/  
**GitHub profile:** https://github.com/Emmy1-tech  
**Featured project:** [AI Career Co-Pilot](https://github.com/Emmy1-tech/ai-career-copilot) · [Live demo](https://ai-career-copilot-emmy.onrender.com)

> The site is intentionally honest about project status. CloudPulse is in development, and the ideas listed on the site are planned projects—not completed products. Skills listed are technologies being practised, not claims of expert proficiency.

## What this portfolio includes

- Responsive layout for mobile, tablet, and desktop
- Accessible navigation, focus states, and reduced-motion support
- Project overview with source-code links and clear status labels
- Technical learning focus and engineering principles
- Project roadmap with future ideas clearly marked as planned
- Basic page metadata for sharing and search previews
- No framework, build step, API key, or paid service required

## Run locally

This is a static website. You can open `index.html` directly in a browser, or serve the folder with a local development server.

For example, if Python is installed:

```bash
python -m http.server 8000
```

Then open http://localhost:8000.

## Deploy with GitHub Pages

1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, select **Deploy from a branch** if that is the configured deployment method.
3. Select the `main` branch and the `/(root)` folder, then save.
4. Wait for the Pages deployment workflow to finish.
5. Open the published URL in a private/incognito window or on a device that is not signed in to GitHub.

Repository: https://github.com/Emmy1-tech/Portfolio  
Expected project-site URL: https://emmy1-tech.github.io/Portfolio/

If the page returns a 404, confirm the Pages source and check the latest deployment under the repository's **Actions** tab. A successful workflow is useful evidence, but the final URL still needs to be opened and tested.

## Current project status

### AI Career Co-Pilot — live portfolio demo

A full-stack career workspace for resume feedback, job-description matching, application tracking, and interview practice. The hosted demo is available at [ai-career-copilot-emmy.onrender.com](https://ai-career-copilot-emmy.onrender.com). It has no sign-in or per-user data isolation, and its hosted JSON storage is not durable; do not enter real resumes or sensitive information. See the [source repository](https://github.com/Emmy1-tech/ai-career-copilot) for setup, tests, and current limitations.

### CloudPulse — in development

A cloud-monitoring dashboard concept used to practise a Python/FastAPI backend, SQLite data storage, a React/TypeScript interface, and software quality workflows. Consult the [CloudPulse repository](https://github.com/Emmy1-tech/CloudPulse) for current implementation details and known issues.

### Planned projects

- **Job Application Tracker:** CRUD workflows, form validation, filtering, and database modelling.
- **API Status Monitor:** endpoint checks, response-time history, and error handling.
- **Accessible UI Component Lab:** reusable components, keyboard support, responsive layouts, and tests.

These ideas should be marked complete only after working implementations, documentation, and test evidence exist.

## Roadmap for a stronger engineering portfolio

- [ ] Confirm the public site works on mobile and desktop.
- [ ] Fix and verify the CloudPulse live deployment.
- [ ] Add a clear README, setup steps, screenshots, and known limitations to each project.
- [ ] Add automated tests for core behaviour and keep CI passing.
- [ ] Document architecture and key technical decisions.
- [ ] Complete and verify the Meta Front-End Developer Professional Certificate before listing it as earned.
- [ ] Build one additional end-to-end project with meaningful validation, error handling, tests, and a public demo.
- [ ] Add a résumé link and professional contact method when ready to publish them.

## Tech

HTML · CSS · JavaScript · GitHub Pages

---

This portfolio is a living record of learning and shipped work. It should be updated as implementations, tests, and project outcomes are verified.

## Additional portfolio and technical review

The original live-site link and GitHub profile above are retained. There are now two live portfolio experiences:

| Portfolio | Link |
| --- | --- |
| Original GitHub Pages portfolio | https://emmy1-tech.github.io/Portfolio/ |
| Additional Emmy Portfolio | https://emmy-portfolio-dev.epiclamb21.chatgpt.site/ |

**For hiring teams:** read the [project engineering notes](./PROJECTS.md) for front-end and back-end implementation details, architecture, API/data flows, test scenarios, reproducible setup links, trade-offs, demo walkthroughs, and current limitations.

The additional review covers:

- **CloudPulse:** React/TypeScript, a typed API layer, FastAPI/Pydantic, SQLAlchemy/SQLite, simulated incident workflows, tests, CI, and demo/local separation.
- **AI Career Copilot:** browser-native interfaces, Express JSON APIs, application tracking, optional server-side Gemini integration, validation/error handling, queued local storage, and API tests.
- **Portfolio engineering:** responsive CSS, keyboard focus states, reduced-motion support, and the original static deployment.

Project descriptions point to source files and workflow results. Planned improvements are labelled separately from implemented behavior.
