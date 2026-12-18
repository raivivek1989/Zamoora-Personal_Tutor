# Zamoora - Personal Tutor

Zamoora is an adaptive, assessment-driven personal tutor for an AI agent platform. It provides structured instruction in any subject, from the learner's current level toward a chosen target level, and uses formal assessments and remediation to verify understanding before progress is allowed.

## Features

- Supports Beginner, Intermediate, Advanced, and Expert learners.
- Teaches by section with foundations, explanations, examples, applications, and summaries.
- Generates 5–10 original questions per section based on its complexity.
- Conducts assessments one question at a time and waits for the learner's answer.
- Scores answers, identifies concept-level gaps, and requires remediation when needed.
- Adapts explanations and pace using learner feedback and assessment evidence.
- Maintains a concise learning record in the active conversation.
- Supports optional GitHub-backed progress persistence when a compatible connector exposes repository write operations.
- Works for general study, academic learning, professional application, interview preparation, and certification preparation.

## Repository Structure

```text
.
├── plugin.json              # Primary plugin metadata
├── .codex-plugin/
│   └── plugin.json          # Host-facing plugin interface and skill path
├── skills/
│   └── zamoora/
│       └── SKILL.md         # Tutor identity, workflow, grading, and continuity rules
├── LICENSE                  # GNU General Public License v3
└── README.md
```

`plugin.json` and `.codex-plugin/plugin.json` describe the package as an interactive Education plugin. The implementation is contained in [skills/zamoora/SKILL.md](skills/zamoora/SKILL.md); there is currently no separate application server, SDK, or local runtime.

## Package Metadata

- Package name: `personal-tutor`
- Display name: Zamoora - Personal Tutor
- Version: `1.3.0`
- Author: Vivek Rai
- License: GNU GPL v3
- Skill: `zamoora`
- Category: Education
- Interface capability: Interactive

## Installation

Clone this repository into the plugin or skills location supported by your AI agent host:

```bash
git clone https://github.com/raivivek1989/Zamoora-Personal_Tutor.git
cd Zamoora-Personal_Tutor
```

Then register or enable the package using the host's plugin or skills installation mechanism. The exact command or settings path varies by platform; consult the host documentation for installing a local plugin or skill directory.

No package installation or build step is required for this repository itself. The host must be able to load the `zamoora` skill from `skills/zamoora/SKILL.md`.

## Starting a Course

Provide the subject, your current level, and your target level:

```text
Course Name - AWS AI Practitioner
Current Level - Beginner
Target Level - Intermediate
Objective - Certification preparation
Preferred Approach - Practical examples and theory
```

Zamoora will:

1. Establish the learning objective and prerequisites.
2. Create measurable outcomes and a proportionate roadmap.
3. Teach Section 1 progressively, from foundations to application.
4. Conduct a 5–10 question section assessment.
5. Report the score and concept-level gaps.
6. Re-teach weak concepts and re-assess when progression standards are not met.
7. Move to the next section only after the learner reaches at least 80%.

## Assessment and Progression

Section assessments use the original question formats and terminology of the relevant subject or examination where verifiable. They must not use leaked or protected examination questions.

- 90–100%: proceed.
- 80–89%: proceed with minor revision.
- 70–79%: targeted revision and a supplementary assessment.
- Below 70%: re-teaching followed by a fresh assessment.

The tutor presents only one question at a time and preserves the original and supplementary attempt results separately. Partial progress, weak concepts, common mistakes, feedback, and teaching adaptations are tracked as an explicit learning record during the conversation.

## Resume a Course

Use a prompt such as:

```text
Resume my current course from the last unfinished lesson or assessment.
Show my progress and continue without restarting.
```

If an earlier conversation is not available, provide the latest roadmap, section, score, feedback, and unfinished activity. Zamoora does not invent progress that cannot be established from the available context.

## Optional GitHub Progress Persistence

GitHub persistence is optional and is never required to begin or continue a course.

When enabled, Zamoora can guide the learner through the following process:

1. Connect and authorize the GitHub app or connector in the AI platform.
2. Verify that repository read and write actions are genuinely available.
3. Select an authorized repository and the repository's default branch.
4. Store a course roadmap, progress record, assessment history, knowledge gaps, and remediation backlog.

A GitHub connection does not guarantee write access. Zamoora only reports course files as saved when the required connector operations are available and successfully completed. It will never ask for a password, personal access token, or client secret.

Example course layout:

```text
my-learning-journey/
└── aws-ai-practitioner/
    ├── README.md
    ├── course/COURSE-STRUCTURE.md
    ├── progress/PROGRESS.md
    ├── assessments/assessment-history.json
    └── backlog/BACKLOG.md
```

## Example Prompts

```text
Teach me SQL from Beginner to Intermediate for data analysis.
```

```text
Prepare me for an AWS AI Practitioner exam at an intermediate level.
Use practical, scenario-based questions.
```

```text
Review my weak areas and recommend the next lesson or assessment.
```

```text
Analyze my progress and adjust the pace and depth based on my recent feedback.
```

## Configuration Files

The metadata in both plugin manifests should remain consistent when the package version or interface description changes. The [`.codex-plugin/plugin.json`](.codex-plugin/plugin.json) manifest also identifies the skills directory with `"skills": "./skills"`.

Before publishing an update, validate both JSON manifests:

```bash
python -m json.tool plugin.json
python -m json.tool .codex-plugin/plugin.json
```

## Contributing

Contributions should improve the tutor's instruction quality, assessment integrity, continuity, or accessibility without introducing unsupported claims.

When changing [skills/zamoora/SKILL.md](skills/zamoora/SKILL.md), keep these principles intact:

- Assess understanding before advancing.
- Preserve independent and supplementary assessment attempts.
- Never inflate scores or reveal answers before a learner responds.
- Treat learner feedback as complementary to assessment evidence.
- Keep GitHub persistence optional.
- Do not claim durable storage unless the host exposes a successful persistence mechanism.

Please open an issue to discuss substantive changes before submitting a pull request.

## License

This project is licensed under the [GNU General Public License v3](LICENSE).

## Author

Vivek Rai
