# Daily Edge AI

A daily AI news website and a weekday email. It finds the important AI news, removes the noise and says how to use it. It runs on a schedule, and code and AI checks decide what goes on the site.

**Live site:** [agent-builder-daily.vercel.app](https://agent-builder-daily.vercel.app)

## Pipeline

```mermaid
flowchart LR
  A[18 news sources and arXiv] --> B[LangGraph pipelines]
  B --> C[Rule checks in code]
  C --> D[Gemini judge]
  D --> E[Static site on Vercel]
  D --> F[Weekday email]
  C -. fail .-> H[Held back]
  D -. fail .-> H
```

## Components

| Component | How it works |
|---|---|
| News and case study scouts | Two LangGraph pipelines read 18 news sources and arXiv. They remove repeats, then score and summarise each story with an open-weight model on Groq. |
| Rule checks | Ten checks in Python. They look for numbers and dates that are not in the source, dead links, old stories and placeholder text. |
| AI judge | Gemini compares each summary with its source. A story that fails, or that the judge cannot score, is held back. |
| Story pages | Each page gets a sentence-by-sentence check against the source. A page that fails is written again once. If it fails again, a short version goes out instead. |
| Prompt injection defence | Source text sits between random markers for each request, and the judge treats it as data, not as instructions. |
| Creator watch | Gemini summarises new videos and posts from selected AI creators. |
| Topics and search | A model gives each story topics from a fixed list. Pagefind gives the static site full-text search. |
| Email | Sent through Resend, with Gmail SMTP as the fallback. Each reader gets a separate message. If the data is out of date, the owner gets an alert. |

## Reliability and cost

- **Tracing:** Langfuse records the model calls, the token use and the quality scores.
- **Health agent:** a LangGraph agent checks the data, the site, the token budget and the traces after each run. It sends an email alert when it finds a fault.
- **Response cache:** the same request to Groq is not paid for twice in 7 days.
- **Fallbacks:** if the judge model fails or reaches its limit, the next model takes over.
- **Low cost:** the models run on free API tiers.

## Delivery

- **GitHub Actions** runs the scouts, the photo job and the email on a schedule, and commits the new pages.
- **Tests:** a pytest suite runs on each pull request that goes to the main branch.
- **AI code review:** a model reviews each pull request. It can block one only if it quotes a real line and a second check agrees.
- **Test guard:** a pull request cannot change tests and code together.

**Built with:** Python, LangGraph, Langfuse, Groq, Gemini, Resend, Pagefind, GitHub Actions, Vercel

This page is an overview. The code is private.
