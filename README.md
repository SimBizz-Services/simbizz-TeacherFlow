# SimBizz TeacherFlow

**A SimBizz AI teaching companion for planning and delivering structured lessons.**

SimBizz TeacherFlow helps teachers turn lesson notes and learning resources into a detailed AI lesson brief, then bring the generated lesson back into a guided classroom view.

> **No AI API keys required.** The application does not connect to or control AI chat websites. Copy the lesson brief into the AI platform you already use, attach original materials there, then paste the AI response back into SimBizz TeacherFlow.

## Features

- Lesson context: topic, subject, grade, learner age, prior knowledge, duration and language.
- Source notes and file attachments handled in the local browser.
- Structured AI prompt with teacher dialogue, learner questions, expected answers, examples, activities, assessment and recap.
- Manual handoff to ChatGPT, Claude and Gemini.
- Guided lesson presentation with step-by-step navigation.
- Local lesson storage in the browser.
- Export lesson plans as Markdown, Word-compatible documents or PDF via browser print.
- Portable SimBizz TeacherFlow teaching skill and platform setup guidance.

## Run locally

No build step, API key, server database or framework is required.

1. Download or clone this repository.
2. Open `index.html` in a modern browser. For best results, run a local server:
   - Linux/macOS: `python3 -m http.server 8000`
   - Windows: `py -m http.server 8000`
3. Visit `http://localhost:8000`.

## AI workflow

1. Prepare the lesson context and add source notes.
2. Copy the generated teaching brief.
3. Open ChatGPT, Claude or Gemini and paste the brief. Attach the original source files directly in that AI chat.
4. Copy the AI-generated lesson plan back into SimBizz TeacherFlow.
5. Save the lesson and use Guided Teaching mode.

The workflow is intentionally manual. It supports free AI chat accounts and does not use provider APIs. Provider-specific skill installation depends on each provider's current plan and feature availability.

## GitHub Pages

This is a static website. In the repository, open **Settings → Pages**, select **Deploy from a branch**, choose `main` and `/(root)`, then save.

The expected Pages address is:

https://simbizz-services.github.io/simbizz-TeacherFlow/

A repository administrator must enable Pages and confirm the published address in Settings → Pages.

## Privacy and limitations

- There is no application backend. Lesson records are saved in this browser's local storage.
- Files are not uploaded to SimBizz TeacherFlow. Attach source files separately to the AI chat you choose.
- AI chat websites are not controlled by this application; use their normal file-upload and chat interfaces.
- Image, video and audio attachments may need a transcript or description in the source notes. This release does not render media files.
- Review AI-generated teaching material for factual accuracy, age suitability, accessibility and classroom safety.

## AI teaching skill

Download the [SimBizz TeacherFlow skill ZIP](skill/simbizz-teacherflow-ai-skill.zip), or inspect [SKILL.md](skill/SKILL.md) and the [quick-start prompt](skill/QUICK-START-PROMPT.md). Provider-specific setup notes are included in the same folder.

## About SimBizz

SimBizz TeacherFlow is developed, maintained and owned by **SimBizz**. The project is published under the **SimBizz-Services** GitHub organisation.

- Official repository: https://github.com/SimBizz-Services/simbizz-TeacherFlow
- SimBizz organisation: https://github.com/SimBizz-Services

The application, original source code, product identity and SimBizz branding remain the property of SimBizz. User-created lesson content and materials remain the property of their respective owners.

## Licence

**SimBizz Restricted Use License (SRUL) 1.0.** Everyone may use the unmodified application under the terms of the licence. Modification, rebranding and derivative works are not permitted without prior written permission from SimBizz. See [LICENSE](LICENSE) for the complete terms.

---

© 2026 SimBizz. All rights reserved.
