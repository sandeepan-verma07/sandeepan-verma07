[![Sandeepan Verma, Full-stack & AI engineer. Reliable software for real workflows.](profile-banner.png)](https://www.sandeepanverma.in/)

I build web products and LLM features for teams in India and Australia. I’m a B.Tech CSE (AI/ML) student at KIIT.

[Portfolio ↗](https://www.sandeepanverma.in/) · [LinkedIn ↗](https://www.linkedin.com/in/sandeepan-verma-28661a336/)

## Start here · Shortlist

I built the candidate portal and HR dashboard that **The Birbal uses to run weekly hiring drives** for hundreds of candidates. The team can invite candidates in bulk, score them against a shared rubric, and track interviews in one workspace.

**[Try the role switcher ↗](https://shortlist.sandeepanverma.in/#role-tab-admin)** · [Watch the 55-second product tour ↗](https://shortlist.sandeepanverma.in/#tour) · [Read the case study ↗](https://www.sandeepanverma.in/hiring-platform)

Pick **Admin**, **HR**, or **Interviewer** in the demo to see how the workspace changes for each role.

<details>
<summary><b>Under the hood · Where I enforced access</b></summary>

The React app shows the workspace for each role. FastAPI checks permissions at the API endpoints, and PostgreSQL row-level policies scope which candidate records each role can see. The interviewer view is limited to assigned candidates. Changes to hiring stages, rubrics, and access go into an audit log.

```mermaid
graph TD
    A[Candidate portal] --> C[FastAPI endpoints]
    B[HR dashboard] --> C
    C --> D[PostgreSQL with row-level security]
    C --> E[Object storage for résumés]
```

</details>

## Applied AI · The Teacher App

At **Bharti Airtel Foundation**, I contributed to the team’s content-generation API for The Teacher App, which serves **250,000+ teachers**. The API turns a teacher’s answers into course plans, worksheets, and teaching plans.

<details>
<summary><b>What I worked on · Prompt templates and output checks</b></summary>

I worked on structured prompts for each output type and checks to keep generated materials aligned with the teacher’s inputs. I also supported backend data pipelines and CI/CD workflows during the internship.

</details>

## Open the code

- **Calibre 208** · A scroll-driven Three.js product page that pulls a watch apart to show its movement. [Try it live ↗](https://watch-ui-six.vercel.app/) · [Source](https://github.com/sandeepan-verma07/watch-UI)
- **Multi-user RAG chatbot** · A Python chatbot that retrieves from uploaded PDFs and the web, with LangChain, Qdrant, and Gemma 3. [Source and architecture](https://github.com/sandeepan-verma07/GFG_RAG_project)
