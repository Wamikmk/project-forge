# Resume Framing

Used by Phase 5. The point of drafting bullets before any code exists is that it forces the project to be built toward a provable outcome. If you cannot write the bullet now, the project is missing the thing that would make it worth listing, and that is better to find before building than after.

A resume bullet has three jobs: survive a six-second human skim, pass an automated keyword screen, and hold up when the interviewer asks "how did you do that?" Every bullet you draft has to serve all three.

## Bullet pattern

Use the "accomplished X by doing Y, measured by Z" shape. Lead with the impact, name the technical means, end with the number.

- Weak: "Built a web app for user scoring."
- Strong: "Built a FastAPI service that scored [N] idle users by conversion likelihood and generated personalized outreach, lifting reactivation by [X] percent."

The strong version names the impact (reactivation lift), the means (FastAPI, scoring, generation), and a measured result. Each is a thing the user can defend in an interview.

## Metric placeholders

Write the numbers as placeholders now: [N], [X percent], [Y ms], [Z models]. The user fills them after building and measuring. Two rules:

- Choose placeholders that force the project to produce that measurement. A bullet promising a latency number means the build has to measure latency. This is the point: the bullet shapes what gets instrumented.
- Never ship a real number that was not measured. A placeholder waiting to be filled is honest; an invented metric is not, and the user values that line.

## ATS rules

Resumes are often read first by an automated keyword screen, then skimmed by a human. So:

- Use the literal skill terms the target role lists (the exact framework and technique names), not clever synonyms. Match the role's own language.
- Keep the bullet as plain text. Avoid burying claims in tables, columns, or graphics that a parser drops.
- Put the most role-relevant term early in the bullet, where a six-second skim lands.

## Aim at the role

Point the verbs and the metric at what the target role screens for:

- Data science: modeling choices, experimentation, evaluation metrics, the size and messiness of the data.
- ML engineering: pipelines, deployment, latency and throughput, scale, reliability.
- Python backend: API design, request handling, data integrity, performance under load.

Pick the metric the target role would actually care about. A backend role wants throughput and reliability numbers; a data science role wants accuracy and lift. The same project can be framed for either, so frame for the role from Phase 1.
