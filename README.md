# Zamoora - Personal Tutor

**An adaptive, assessment-driven personal tutor for structured learning, practical skill development, certification preparation, and interview preparation.**

Zamoora - Personal Tutor helps learners progress from their current level towards a defined target level. It builds a course roadmap, teaches one section at a time, assesses understanding, identifies knowledge gaps, and adapts future teaching using assessment results and learner feedback.

- **Current release:** v1.4.0
- **Project type:** ChatGPT plugin containing a tutoring skill
- **Distribution:** Free and open source
- **License:** MIT
- **Primary use:** Guided learning in ChatGPT

> This repository contains the plugin package and documentation. It is not an independently hosted AI service. Use requires a compatible ChatGPT environment that supports personal plugin ZIP imports and the relevant features.

## Contents

- [What it does](#what-it-does)
- [Key capabilities](#key-capabilities)
- [Requirements](#requirements)
- [Download the plugin](#download-the-plugin)
- [Install the plugin in ChatGPT](#install-the-plugin-in-chatgpt)
- [Initial configuration](#initial-configuration)
- [Start your first course](#start-your-first-course)
- [How learning works](#how-learning-works)
- [Optional GitHub progress tracking](#optional-github-progress-tracking)
- [Example prompts](#example-prompts)
- [Privacy and security](#privacy-and-security)
- [Troubleshooting](#troubleshooting)
- [Updating the plugin](#updating-the-plugin)
- [Limitations](#limitations)
- [Contributing](#contributing)
- [License](#license)

## What it does

Personal Tutor is designed for structured learning rather than isolated question-and-answer exchanges. It supports a wide range of legitimate subjects, including:

- Artificial intelligence and machine learning
- Cloud platforms and cloud architecture
- Software engineering and programming
- DevOps, platform engineering, and cybersecurity fundamentals
- Industry certification preparation
- Technical and behavioural interview preparation
- Academic subjects and professional development

The learner chooses a subject, current level, target level, and learning objective. The tutor creates a roadmap and guides the learner through it.

## Key capabilities

### Learner-level adaptation

Four expertise levels are supported: **Beginner, Intermediate, Advanced, and Expert**. Teaching depth, vocabulary, examples, exercises, and assessment difficulty are adapted to the learner's level and demonstrated understanding.

### Structured course roadmap

The tutor establishes learning outcomes, prerequisites, sections, lessons, and practical milestones. It presents the roadmap before teaching begins.

### Section-by-section teaching

Each section follows a structured sequence:

1. Section purpose and learning outcomes
2. Foundations and core vocabulary
3. Progressive explanations and common misconceptions
4. Analogies where they genuinely help
5. Realistic examples
6. Technical depth appropriate to the learner
7. Practical application, exercises, or case studies
8. Summary and assessment readiness

### Exam-style section assessments

At the end of each section, the tutor creates **5 to 10 original questions**, selected according to section complexity. Question types can include multiple-choice, multiple-select, scenario-based, case-study, conceptual, problem-solving, practical application, and code/configuration interpretation questions.

Questions are presented **one at a time**. The tutor waits for the learner's response before continuing and does not intentionally reveal the answer key during an active assessment.

For certification preparation, it aims to reflect publicly documented exam objectives and formats. It generates original practice questions rather than using leaked question dumps or reproducing protected exam questions. If the official format cannot be verified, the assessment is labelled an exam-style simulation.

### Strict grading and performance reports

The tutor evaluates responses against an answer key and scoring criteria. Reports can include scores, correct and incorrect responses, explanations, question-wise analysis, knowledge gaps, recurring mistakes, and a progression decision.

A score of at least **80%** is required to proceed directly to the next section. Scores from 70% to 79% require targeted revision and a supplementary assessment. Scores below 70% require re-teaching of weak concepts and a fresh supplementary assessment.

### Adaptive remediation

Concepts are classified as:

- **Secure:** Correctly understood and applied
- **Developing:** Partially understood or inconsistently applied
- **Needs reteaching:** Misunderstood or not yet applied successfully

The tutor changes its teaching approach when a learner struggles, then checks whether the learner can apply the concept independently.

### Learner feedback and teaching adaptation

The tutor may request brief feedback about clarity, depth, pace, examples, practical relevance, and confidence. It uses feedback alongside assessment evidence to adapt future lessons. Feedback does not replace objective assessment results.

### Final examination and completion report

After all sections and progression requirements are complete, the tutor conducts a cumulative examination, normally approximately 25 to 40 questions, adjusted to the subject. The final report distinguishes conceptual knowledge, practical application, and examination performance. A score of at least 80% is required for successful course completion. Practical competencies may also be required when relevant.

The tutor then recommends exactly two logically connected next topics.

### Optional GitHub learning-record persistence

If GitHub integration and the required write permissions are available, learners can choose to maintain course records in their own repository. Records may include course structure, progress, assessment attempts, knowledge gaps, and remediation backlog.

GitHub is optional. It is not required to start or complete a course. The tutor must not claim that information has been saved unless the relevant operation succeeded.

## Requirements

1. A ChatGPT account with access to Plugins and personal plugin ZIP importing.
2. ChatGPT on the web.
3. The packaged Personal Tutor ZIP downloaded from this project's Releases page.

Some plans, workspaces, regions, and managed accounts may not expose plugin import. Workspace administrators can also restrict these capabilities. If the import option is unavailable, check your account or workspace settings and the current OpenAI Help Center instructions.

**No API key, paid hosting, or separate Zamoora subscription is required to use the tutoring instructions.** ChatGPT access, plan limits, and feature availability are controlled by OpenAI and are separate from this open-source project.

## Download the plugin

1. Open this project's GitHub repository.
2. Select **Releases**.
3. Open the latest stable release.
4. Under **Assets**, download the packaged file named similar to `personal-tutor-v1.3.0.zip`.
5. Save the ZIP file to your computer.

**Important:** Download the packaged plugin ZIP attached to the release. Do not assume GitHub's automatically generated **Source code (zip)** archive is the correct import package. The source archive may contain an extra parent directory or repository files that are not part of the plugin package.

If the release does not contain a packaged plugin ZIP, check the release notes or contact the maintainer before attempting installation.

## Install the plugin in ChatGPT

The following describes importing a personal plugin ZIP in ChatGPT on the web. OpenAI may change labels or navigation, and the option may not be available to every account or workspace.

1. Open [ChatGPT](https://chatgpt.com/) in a web browser and sign in.
2. Open **Plugins** from the ChatGPT sidebar.
3. Open the plugin directory or Plugins page.
4. Select **Add** and then **Add ZIP file** (the label may vary).
5. Browse to the `personal-tutor-v1.3.0.zip` file you downloaded.
6. Select the ZIP and wait for ChatGPT to import and scan it.
7. If ChatGPT displays a review or confirmation step, inspect the plugin information and follow the on-screen instructions.
8. Confirm that **Zamoora - Personal Tutor** appears in your personal or installed plugins.

If **Add ZIP file** is missing, your account, workspace, or interface may not support personal plugin ZIP imports. Do not pay a third party to enable it. Check the current [Plugins in ChatGPT guide](https://help.openai.com/en/articles/20001256-plugins).

### Start using the installed plugin

1. Start a **new chat**.
2. Invoke the plugin by typing `@` and selecting **Zamoora - Personal Tutor**, if it appears in the mention picker. You may also select it from the composer or Plugins menu where available.
3. Enter a course request, for example:

   `Start a new course: AWS AI Practitioner. Current level: Beginner. Target level: Intermediate. Objective: Certification preparation.`

4. Answer any initial questions the tutor asks.
5. Review the proposed roadmap. The tutor should begin the first section after presenting it.

Invocation and availability can vary by ChatGPT interface. If the plugin does not appear, check that it is installed and enabled, then start a new chat.

## Initial configuration

When you start a course, provide enough information for the tutor to build a useful learning plan.

| Configuration | What to enter | Example |
|---|---|---|
| Course or subject | Topic you want to learn | AWS AI Practitioner |
| Current level | Your present expertise | Beginner |
| Target level | Level you want to reach | Intermediate |
| Learning objective | Why you are learning | Certification preparation |
| Preferred approach | How you learn best | Theory and practical examples |

You can provide all details in one message. If you omit an optional preference, the tutor can use a reasonable default rather than blocking the course.

### Recommended first message

Copy, edit, and send this after invoking Personal Tutor:

```text
Start a new course.

Course name: AWS AI Practitioner
Current expertise: Beginner
Target expertise: Intermediate
Learning objective: Certification preparation
Preferred approach: A combination of clear theory, practical examples,
real-world scenarios, and hands-on exercises.

Please assess my starting context, create a structured course roadmap,
explain the assessment and progression rules, and then begin Section 1.
```

Replace the example subject and levels with your own.

### What happens next

The tutor should:

1. Confirm the course context without asking you to repeat information already supplied.
2. Explain the subject and why it matters.
3. Define measurable learning outcomes.
4. Identify prerequisites and diagnostic gaps.
5. Present the course roadmap.
6. Explain section assessments, grading, remediation, and the final examination.
7. Start teaching Section 1.

Review the roadmap. If it does not match your objective, tell the tutor what to adjust before proceeding.

## Start your first course

**Certification preparation**

```text
Start a course: Microsoft Azure AI Fundamentals (AI-900).
Current level: Beginner.
Target level: Intermediate.
Objective: Certification preparation.
```

**Professional skill development**

```text
Teach me Kubernetes from Beginner to Advanced.
My objective is to use Kubernetes confidently in production
DevOps environments. Include practical scenarios and exercises.
```

**Interview preparation**

```text
Create a structured course for Technical Delivery Manager interview
preparation. My current level is Intermediate and my target is Advanced.
Focus on delivery governance, cloud modernization, stakeholder management,
incident coordination, and scenario-based interview practice.
```

**Academic learning**

```text
Teach me machine learning from Beginner to Intermediate.
Use simple explanations first, then mathematical foundations,
worked examples, and section-wise assessments.
```

## How learning works

The course cycle is:

```text
Discover learner context
        |
        v
Build course roadmap
        |
        v
Teach one section
        |
        v
Conduct section assessment
(5-10 questions, one at a time)
        |
        v
Evaluate answers and score
        |
        v
Remediate weak concepts if needed
        |
        v
Collect learner feedback
        |
        v
Update learning record
        |
        v
Proceed to the next section
        |
        v
Final comprehensive examination
        |
        v
Final performance report
```

### Assessment expectations

- Answer each question independently.
- Do not expect the correct answer during an active examination.
- Ask for clarification before starting if the assessment instructions are unclear.
- If you request a hint during an examination, the tutor should record that assistance and consider it when interpreting the result.
- You may ask to pause. The tutor should preserve the current position in the conversation where possible.
- Supplementary assessments use fresh questions and are tracked separately from the original assessment.

### Progress and continuity

The tutor maintains an explicit learning record in the conversation. Conversation context is the default form of continuity. It cannot guarantee that all progress will be available across unrelated chats.

For important milestones, ask:

```text
Show my current course progress, completed sections, assessment scores,
knowledge gaps, remediation backlog, and next learning activity.
```

You can ask the tutor to provide a progress summary to keep for future reference.

## Optional GitHub progress tracking

GitHub integration is optional. You can use Personal Tutor without connecting GitHub.

### Why connect GitHub?

If GitHub is connected and the necessary repository operations are available and authorized, it can provide a persistent learning record in a repository you control.

Suggested structure:

```text
my-learning-journey/
└── aws-ai-practitioner/
    ├── README.md
    ├── course/
    │   └── COURSE-STRUCTURE.md
    ├── progress/
    │   └── PROGRESS.md
    ├── assessments/
    │   └── assessment-history.json
    └── backlog/
        └── BACKLOG.md
```

### Configure GitHub

1. In ChatGPT, open **Settings** and locate **Apps** or the app directory. Labels may vary.
2. Search for **GitHub**.
3. Open the GitHub app and select **Connect**.
4. Sign in to GitHub when prompted.
5. Review the requested permissions carefully.
6. Grant access only to repositories you are comfortable authorizing.
7. Return to your Personal Tutor conversation.
8. Ask Personal Tutor to verify whether GitHub actions are available in the current environment.
9. Select the repository you want to use.
10. Confirm the course folder and explicitly authorize the intended synchronization behaviour before any write operation.

Example prompt:

```text
I want to enable GitHub progress tracking for this course.
Please check whether GitHub is connected and whether the required
repository read and write operations are available.

Use my selected private repository and create a separate folder
for this course. Show me the proposed repository and folder scope
before making any changes. Do not overwrite existing files.
```

### GitHub safeguards

- Prefer a **private repository** for personal learning records.
- Connecting GitHub does not, by itself, authorize the tutor to write data.
- Review the repository, folder, and synchronization scope before authorizing writes.
- Never share GitHub passwords, personal access tokens, API keys, or other credentials in chat.
- Do not store confidential employer information, customer data, secrets, or proprietary code in learning records.
- Review content before committing it to GitHub.
- The tutor must verify successful write operations before reporting synchronization as successful.
- If GitHub is unavailable or synchronization fails, continue learning in the conversation. The tutor should report the actual synchronization status.
- Disconnecting GitHub stops future synchronization; it does not delete records already committed to your repository.

### Skip GitHub or enable it later

To skip setup:

```text
Skip GitHub for now and continue the course.
```

To enable it later:

```text
I want to enable GitHub progress tracking for my existing course.
Please reconstruct only the learning history available in this conversation
and identify any missing historical records before syncing.
```

Do not assume GitHub integration is available to every learner. Availability depends on ChatGPT, the connected account, permissions, and the tools exposed in that environment.

## Example prompts

| Goal | Example prompt |
|---|---|
| Start a course | `Start a new course on Generative AI. My level is Beginner and target is Intermediate.` |
| Resume learning | `Resume my existing course from the last unfinished activity.` |
| View roadmap | `Show the complete course roadmap and my current position.` |
| Clarify a concept | `Explain this concept again using a different example.` |
| Request more depth | `Go deeper into the technical architecture and implementation details.` |
| Practice | `Give me an additional practical exercise on this topic.` |
| Start an assessment | `I am ready for the section assessment.` |
| Review progress | `Show my scores, knowledge gaps, and remediation backlog.` |
| Pause | `Pause here and give me a summary of where we stopped.` |
| GitHub setup | `Help me configure optional GitHub progress tracking.` |

## Privacy and security

Personal Tutor includes instruction-integrity, assessment-integrity, and integration-safety rules. These are behavioural safeguards, not a substitute for platform security controls or careful information handling.

1. Do not enter passwords, access tokens, API keys, private keys, or authentication cookies into the conversation.
2. Do not submit confidential employer information, customer data, proprietary source code, or personal information unless authorized.
3. Review external files and learning material before sharing them.
4. Review GitHub permissions before connecting your account.
5. Use a private repository for personal progress records.
6. Review content before committing it to GitHub.
7. Remember that a private repository is not an absolute confidentiality guarantee.
8. Do not use the tutor to facilitate harmful, unlawful, or unauthorized activity.

The plugin's instructions cannot override ChatGPT platform rules, account permissions, workspace controls, or safety requirements.

## Troubleshooting

### I cannot find the Plugins menu

The ChatGPT interface and feature availability can vary by account, plan, region, and workspace. Check the current OpenAI Help Center documentation and ask your workspace administrator if you use a managed account.

### I cannot find Add ZIP file

Personal plugin ZIP importing is not available to every account or workspace. Confirm that you are using ChatGPT on the web and that your account has the relevant import capability. A public GitHub repository does not automatically grant import permission.

### ChatGPT rejects the ZIP file

- Confirm that you downloaded the packaged plugin ZIP from the GitHub release assets.
- Do not upload a ZIP containing an extra repository parent folder unless the importer expects it.
- Confirm that the archive contains the plugin package files at the expected level, including `plugin.json` and the skill directory.
- Download the release again if the file may be incomplete.
- Review any validation or security message shown by ChatGPT.

### The plugin does not appear in a new chat

- Confirm that import completed successfully.
- Check the personal or installed plugins area.
- Start a new chat.
- Try invoking it with `@` and selecting its name if it appears.
- Check whether your workspace administrator restricts plugin use.

### GitHub is connected, but synchronization does not work

A connected GitHub account does not guarantee that the tutor has access to write operations. Check the permissions granted to the GitHub app and whether the required operations are available in the current ChatGPT environment. Continue the course without GitHub if synchronization is unavailable.

### My progress is missing in another conversation

Conversation-based continuity is not guaranteed across unrelated chats. Provide the progress summary from your previous conversation, or use your own authorized GitHub learning record if it was successfully configured. The tutor should not invent missing scores or assessment history.

## Updating the plugin

When a new version is released:

1. Open the project's GitHub **Releases** page.
2. Download the latest packaged plugin ZIP.
3. Review the release notes and changes.
4. In ChatGPT, open the Plugins page.
5. Locate the imported plugin and use the available update or replacement workflow. If no update option is offered, follow current ChatGPT instructions for importing the new ZIP and managing the older copy.
6. Start a new chat and verify that the new version is available.

An imported personal plugin is a separate copy. It does not automatically receive updates from this repository. You are responsible for installing new releases.

## Limitations

- Personal Tutor is distributed as a ChatGPT plugin package containing a skill. It is not a standalone web application or hosted chatbot.
- It depends on ChatGPT features and capabilities available to the learner.
- Personal plugin ZIP import may not be available to every account or workspace.
- GitHub integration is optional and depends on the learner's connected account, authorization, and available connector operations.
- The plugin cannot guarantee persistent memory across unrelated conversations without a successfully configured storage integration.
- Certification assessments are original practice simulations. They do not guarantee exam success and are not official examination questions.
- Assessment quality depends on the subject, the accuracy of available reference material, and the learner's responses.
- The plugin cannot guarantee that every answer is error-free. Verify high-impact technical, legal, financial, medical, and safety-related information using authoritative sources and qualified professionals where appropriate.

## Contributing

Contributions, issue reports, documentation improvements, and suggestions are welcome.

Before opening a pull request:

1. Explain the problem or proposed improvement.
2. Keep changes aligned with the project's learning and assessment objectives.
3. Preserve assessment integrity and security boundaries.
4. Do not add instructions that request credentials or weaken authorization controls.
5. Test revised instructions with realistic learner scenarios.
6. Document user-visible changes in `CHANGELOG.md`.

Do not submit leaked certification questions, copyrighted exam dumps, credentials, private learner records, or confidential business information.

For significant changes, open an issue first so the proposed approach can be discussed.

## License

This project is intended to be freely available as open-source software under the **MIT License**. See [`LICENSE`](LICENSE) for the complete license terms.

The MIT License permits use, copying, modification, merging, publication, distribution, sublicensing, and sale of copies, subject to its conditions.

**Free and open source does not mean that third-party platforms are free.** ChatGPT access, account features, usage limits, and optional external services remain subject to their respective providers' terms and policies.

## Project links

- **Source code:** This GitHub repository
- **Releases:** Open the repository's Releases section to download the latest ZIP
- **Issues and feedback:** Use the repository's Issues section
- **License:** [MIT License](LICENSE)
- **OpenAI plugin documentation:** [Plugins in ChatGPT](https://help.openai.com/en/articles/20001256-plugins)
- **OpenAI skills documentation:** [Skills in ChatGPT](https://help.openai.com/en/articles/20001066-skills)

---

**Zamoora - Personal Tutor**

*Learn with structure. Practise with purpose. Demonstrate what you know.*
