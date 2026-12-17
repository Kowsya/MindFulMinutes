# MindfulMinutes – AI Engineering Project

**An Interactive Mindfulness and Thought-Observation Learning Website**

**Author:** Kowsya Mutkundu  
**Student ID:** 25P0620007

[![Live Website](https://img.shields.io/badge/Live-Website-brightgreen)](https://mindfulminutes-6rmm.onrender.com)
[![GitHub Repository](https://img.shields.io/badge/GitHub-Repository-black?logo=github)](https://github.com/Kowsya/MindFulMinutes)

## 1. Project Overview

MindfulMinutes is an educational website inspired by the article **"Let Mind Think And You Simply Be"** by Swami Bhoomananda Tirtha, published on TOI Speaking Tree.

The project explores the relationship between thoughts, awareness and the way people observe their own mental activity.

The main idea is that mindfulness does not necessarily mean eliminating thoughts. Instead, it encourages people to notice their thoughts without immediately reacting to or engaging with every one of them.

MindfulMinutes converts the article's philosophical ideas into a structured and interactive learning experience through:

- Plain-language article explanations.
- Everyday examples and myth-versus-fact cards.
- A guided thought-observation exercise.
- Curated research references.
- Private reflection prompts and tools.
- Additional breathing exercises and mindfulness resources.

**Note:** MindfulMinutes is an educational project. It does not diagnose or treat mental-health conditions and does not replace professional support.

## 2. Live Deployment

Explore the deployed application:

**Website:** https://mindfulminutes-6rmm.onrender.com

**GitHub:** https://github.com/Kowsya/MindFulMinutes

The frontend is deployed on Render as a production website.

## 3. Main Features

| Feature | Description |
|---|---|
| Home | Introduces MindfulMinutes and its central concept. |
| Article Explainer | Explains the selected article through five sections with simple examples. |
| Myth vs Fact | Clarifies common misunderstandings about thought observation. |
| Observe Exercise | Provides a guided five-step thought-observation activity. |
| Exercise Controls | Start, Next, Previous, Stop and Restart controls. |
| Research | Displays six curated research sources with source-type filtering. |
| Reflect | Provides reflection prompts and a thought-rewording tool. |
| Breathing Coach | Suggests simple breathing exercises based on the selected need. |
| Library | Provides short readings and guided mindfulness exercises. |
| Journal | Allows users to write reflection entries stored in the browser. |
| Progress | Displays practice sessions and progress recorded on the device. |
| Theme | Supports Dawn and Dusk themes. |
| Accessibility | Includes keyboard support, a skip link and reduced-motion support. |
| Error Handling | Includes an error boundary and a not-found page. |

## 4. Application Sections

### Home
Introduces the main idea of MindfulMinutes and provides navigation to the other sections. It also includes an interactive thought-stream illustration that encourages users to notice thoughts rather than automatically follow them.

### Article Explainer
Divides the selected article into five sections. Each section includes:
- The idea from the article.
- An explanation in simple language.
- An everyday example.

Myth-versus-fact cards help clarify common misunderstandings. The philosophical perspective is presented separately from scientific evidence.

### Observe Exercise
Provides an optional guided activity with five steps. Users can move forward or backward, stop the exercise and restart it whenever they wish.

The exercise logic is managed through a custom `useExercise` hook, keeping the state transitions separate from the page interface.

The visual pacer and timer are optional. Users are not required to follow a particular breathing rhythm.

### Research
Contains six curated research cards related to mindfulness, attention, acceptance and stress.

Each card provides:
- Source information.
- What the source investigated.
- Why it is relevant.
- Important limitations or cautions.

Users can filter sources by type, including official guidance, systematic reviews and meta-analyses, and experimental studies.

Research descriptions are kept separate from the philosophical article so that scientific sources are not presented as proof of every philosophical claim.

### Reflect
Provides reflection prompts and a wording tool that changes an everyday worry into an observation, such as:

"I will fail the exam."

Becomes:

"I am having the thought that I will fail the exam."

The tool is intended to encourage a different way of observing thoughts, not to guarantee that a thought or feeling will disappear.

### Breathing Coach, Library and Progress
The additional learning features include:
- Short breathing and attention exercises.
- A library of mindfulness exercises and readings.
- A reflection journal.
- A progress section showing completed sessions and practice activity.

## 5. Technology Stack

| Technology | Purpose |
|---|---|
| React | Component-based user interface |
| Vite | Development environment and production build |
| Tailwind CSS | Styling and responsive interface |
| React Router | Page navigation |
| JavaScript / JSX | Application logic and components |
| JSON | Structured article and research content |
| Vitest | Frontend testing |
| React Testing Library | Component and interaction testing |
| Python | Content evaluation scripts |
| FastAPI | Optional API functionality in the project structure |
| Render | Frontend deployment |
| Git and GitHub | Version control and source-code management |

## 6. Architecture and Code Organisation

The application separates page components, reusable interface elements, content and exercise logic.

Some of the important implementation decisions include:

- **Reusable components:** Components such as `ResearchCard` and `ExternalLink` help maintain consistent presentation and behaviour.
- **Custom hook:** `useExercise` centralises the guided exercise's state transitions.
- **Structured content:** JSON files separate article, research and prompt content from the user interface.
- **Error handling:** An error boundary and not-found page provide controlled handling of application errors and unknown routes.
- **Frontend state:** Interactive features use component state to manage user interactions.

This organisation improves readability and makes the application easier to maintain.

## 7. Privacy, Accessibility and Safety

MindfulMinutes follows a privacy-conscious and educational design.

**Privacy**
- No user account is required for the main experience.
- Reflection text is handled in frontend state.
- Journal and progress features use browser-side storage as implemented.
- The project does not require a runtime LLM for its main educational experience.

**Accessibility**
- Skip navigation link.
- Keyboard interaction support.
- Reduced-motion support.
- Controls to stop or restart the guided exercise.

**Safety**
- The website is educational, not a clinical application.
- It does not provide diagnosis or treatment recommendations.
- Exercises are optional and can be stopped at any time.
- Research sources are presented with relevant limitations.
- The application does not promise specific emotional or medical outcomes.

## 8. Testing and Evaluation

The project includes frontend tests and a Python evaluation script.

The recorded output from `python evals/run_evals.py` was:

```json
{
  "pass": 41,
  "fail": 0,
  "warn": 7,
  "not_run": 3
}
```

| Evaluation Result | Count |
|---|---:|
| Pass | 41 |
| Fail | 0 |
| Warning | 7 |
| Not run | 3 |

The evaluation checks selected project content and quality conditions, including article themes, reflection prompts, research metadata, source URLs and caution information.

**Important evaluation notes:**
- Seven warnings remain and require review, particularly research items that have not been manually verified.
- Three checks were not run.
- The recorded result does not mean every possible test or quality check passed.
- Frontend test files are included, but their complete final execution status should be confirmed separately.

## 9. Build and Deployment

The frontend uses Vite for its production build and is deployed through Render.

The recorded production build:
- Transformed 60 modules.
- Generated the production assets.
- Completed in 1.34 seconds.

This is the reported build time, not a live website response-time measurement.

The deployed website is available at:

https://mindfulminutes-6rmm.onrender.com

No measured live page-load benchmark or cost-per-user result is currently reported.

## 10. AI Engineering Approach

AI assistance was used during development to help plan, implement and review the application.

The development workflow was organised into the following phases:

1. Requirements and project scope.
2. React and Vite frontend setup.
3. Page and navigation implementation.
4. Article and research content organisation.
5. Guided exercise implementation.
6. Reusable components and custom hooks.
7. Accessibility and privacy review.
8. Testing and evaluation.
9. Code-quality review.
10. Production build and Render deployment.
11. Documentation and final review.

The project uses prepared and curated content rather than a runtime LLM to generate its main educational explanations. Therefore, model accuracy and LLM inference latency are not applicable evaluation metrics for the current implementation.

## 11. Current Limitations and Future Improvements

The project has some areas that can be improved:

- Manually verify the research sources currently reported as warnings.
- Execute the three evaluation checks that were not run.
- Review npm dependency vulnerability warnings.
- Complete and document the final frontend test run.
- Conduct additional accessibility and usability testing.
- Measure live page performance under realistic conditions.
- Improve the research collection with more verified sources.

## 12. Project Learning Outcomes

Through this project, I gained practical experience in:

- Building a multi-page React application.
- Developing interactive user experiences.
- Managing application state using custom hooks.
- Organising content separately from UI components.
- Implementing frontend testing and evaluation.
- Considering privacy, accessibility and safety during development.
- Deploying a production frontend using Render.
- Using AI-assisted development with structured prompts and code review.

## 13. Author

**Kowsya Mutkundu**  
MSc Artificial Intelligence  
Student ID: 25P0620007

**Project:** MindfulMinutes – AI Engineering

**Live Website:** https://mindfulminutes-6rmm.onrender.com

**GitHub Repository:** https://github.com/Kowsya/MindFulMinutes

---

*MindfulMinutes is an educational project inspired by the article "Let Mind Think And You Simply Be". Its purpose is to make ideas about thoughts and awareness easier to explore through reading, observation and reflection.*
