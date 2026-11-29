[![Sandeepan Verma, Full-stack & AI engineer. Reliable software for real workflows.](profile-banner.png)](https://www.sandeepanverma.in/)

I build web products and LLM features for teams in India and Australia. I’m a B.Tech CSE (AI/ML) student at KIIT.

[Portfolio ↗](https://www.sandeepanverma.in/) · [LinkedIn ↗](https://www.linkedin.com/in/sandeepan-verma-28661a336/)

## Start here · Shortlist

I built the candidate portal and HR dashboard that **The Birbal uses to run weekly hiring drives** for hundreds of candidates. The team can invite candidates in bulk, score them against a shared rubric, and track interviews in one workspace.

### Explore a hiring drive

A candidate has completed an assessment. Open any role to see what that person can do next.

<details>
<summary><strong>Admin</strong> · Who can work on this drive?</summary>

The admin can see every drive, add team members, and control who has access.

</details>

<details>
<summary><strong>HR</strong> · Who moves to the interview round?</summary>

HR reviews completed assessments against the drive’s rubric, builds the shortlist, and sends interview invites.

</details>

<details>
<summary><strong>Interviewer</strong> · What can I see before the call?</summary>

The interviewer opens an assigned candidate’s file, reviews their assessment scores, and adds notes after the interview.

</details>

[Try the live role switcher ↗](https://shortlist.sandeepanverma.in/#role-tab-admin) · [Watch the 55-second tour ↗](https://shortlist.sandeepanverma.in/#tour) · [Read the case study ↗](https://www.sandeepanverma.in/hiring-platform)

<details>
<summary><strong>Under the hood</strong> · Where I enforced access</summary>

The React app shows the workspace for each role. FastAPI checks permissions at the API endpoints, and PostgreSQL row-level policies control which candidate records each role can see. Changes to hiring stages, rubrics, and access go into an audit log.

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
<summary><strong>What I worked on</strong> · Prompt templates and output checks</summary>

I worked on structured prompts for each output type and checks to keep generated materials aligned with the teacher’s inputs. I also supported backend data pipelines and CI/CD workflows during the internship.

</details>

## Open the code

- **Calibre 208** · A scroll-driven Three.js product page where a watch comes apart to reveal its movement. [Try it live ↗](https://watch-ui-six.vercel.app/) · [Source](https://github.com/sandeepan-verma07/watch-UI)
- **Multi-user RAG chatbot** · A Python chatbot that answers questions using uploaded PDFs and web search, with LangChain, Qdrant, and Gemma 3. [Source and architecture](https://github.com/sandeepan-verma07/GFG_RAG_project)
