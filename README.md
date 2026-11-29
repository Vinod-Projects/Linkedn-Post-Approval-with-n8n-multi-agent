# LinkedIn Post Approval with n8n Multi-Agent

An n8n-based workflow for generating, reviewing, refining, and approving LinkedIn posts before publication.

## Overview

This project uses multiple AI agents to turn a topic or draft into a LinkedIn post that can be reviewed by a human before it goes live.

## Features

- Generate post drafts from a topic or brief
- Review content for tone, clarity, grammar, and engagement
- Revise drafts based on structured feedback
- Require human approval before publication
- Send notifications for pending, approved, or rejected posts
- Keep draft and approval status information for auditability

## Workflow

1. **Input** — Submit a topic, draft, or content brief.
2. **Writing agent** — Creates an initial LinkedIn post.
3. **Review agent** — Checks clarity, tone, structure, hashtags, and engagement.
4. **Revision agent** — Applies feedback and improves the draft.
5. **Human approval** — A reviewer approves or requests changes.
6. **Publish or retry** — Approved posts proceed to the publishing step.

## Example

**Input**

```text
Topic: AI in project management
Audience: Product and engineering leaders
Tone: Professional and insightful
```

**Generated post**

```text
AI is transforming project management by helping teams identify risks earlier,
automate repetitive work, and make more informed decisions.

The real opportunity is not to replace project managers. It is to give them better
visibility and more time for leadership, planning, and collaboration.

How is your team using AI today?

#ProjectManagement #ArtificialIntelligence #Leadership
```

## Requirements

- n8n: self-hosted or n8n Cloud
- API credentials for an AI provider
- LinkedIn publishing credentials, if automatic publication is enabled
- Optional Slack, email, or webhook notification integration

## Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/Vinod-Projects/Linkedn-Post-Approval-with-n8n-multi-agent.git
   cd Linkedn-Post-Approval-with-n8n-multi-agent
   ```

2. Import the workflow JSON file into n8n.

3. Configure credentials for:

   - Your AI provider
   - LinkedIn, if publishing automatically
   - Slack, email, or your selected approval channel

4. Configure the workflow settings and API credentials in n8n.

5. Activate the workflow and test it with a draft.

## Human Approval

The approval stage should include:

- Generated post preview
- Reviewer comments
- Approve action
- Reject or revise action
- Revision history
- Final publication status

## Suggested Repository Structure

```text
Linkedn-Post-Approval-with-n8n-multi-agent/
├── workflows/
│   └── linkedin-post-approval.json
├── prompts/
│   ├── writer.md
│   ├── reviewer.md
│   └── revision.md
├── docs/
│   └── setup.md
└── README.md
```

## Security

- Store credentials in n8n credentials or environment variables.
- Never commit API keys or access tokens.
- Restrict workflow access to authorized users.
- Validate and secure approval webhooks.
- Review generated content before publishing.

## License

Add an appropriate license for this project.