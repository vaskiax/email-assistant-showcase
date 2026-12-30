# Email assistant

English | [Español](README.es.md)

**Four agents that turn an inbox into drafts ready to review.**

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/email-en-dark.svg"><img src="assets/email-en-light.svg" width="100%" alt="Four agents that turn an inbox into drafts ready to review"></picture>

> The source code is private. This page explains the project without client data or infrastructure details.

The assistant reads incoming email from Gmail, Outlook, iCloud or GoDaddy, decides what deserves an answer, looks up the business context and writes a reply. The user can review each draft or allow automatic sending, which only happens above a confidence level they choose.

## How it works

```mermaid
flowchart LR
    M["Mailboxes"] --> GW["Go gateway"]
    GW -->|queues| J["Pipeline job"]
    subgraph Agents
      G["Filter"] --> R["Research"] --> W["Write"] --> F["Format"]
    end
    J --> G
    R <--> KB[("Knowledge base")]
    F --> D["Draft"]
    D --> H{"Approve, regenerate or reject"}
```

## What makes it interesting

- **One job per agent.** Filtering, research, writing and formatting are deployed separately, so each can be evaluated and changed alone.
- **The interface never waits.** The pipeline takes 10 to 30 seconds, so requests return at once and the work continues in a background job.
- **Two walls between users.** Every read and write goes through a data layer tied to the verified user, and database rules enforce the same limit again.
- **Answers use business context.** The research agent searches the user's knowledge base by meaning before anything is written.
- **Checks in the pipeline.** Workflows cover secret scanning, dependency and container audits, builds and an evaluation run against a golden set of emails.

## Stack

Go, Python, Gemini on Vertex AI, Vertex AI Vector Search, Firestore, Firebase Auth, Cloud Run and Cloud Run Jobs, Terraform, GitHub Actions.

[More projects by Andrey Gonzalez](https://github.com/vaskiax)
