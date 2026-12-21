# Design walkthrough

[← Portfolio](../README.md)

The following are original Point design artifacts. Captions describe intended behavior, not functioning software.

## Information architecture

![Original Point information architecture](../assets/process/information-architecture.png)

The architecture separates loading, main content, search, and age settings. The main content branches into articles and chapters; a chapter contains concepts, videos, and games. This supports both topic discovery and a more structured learning sequence.

## Screen-level decisions

| Screen | Intended user task | Design evidence | Retrospective question |
|---|---|---|---|
| Welcome | Recognize the product | Pastel brand treatment | Does the introduction lead clearly into learning? |
| Learning home | Find a chapter | Age control, chapter cards, and search icon | Is the hierarchy clear to the intended age groups? |
| Scenario selection | Choose a situation to explore | Numbered scenario grid and navigation controls | Do images and numbers communicate what each scenario teaches? |
| Scenario question | Consider a response | Prompt, answer choices, and audio-like control | Are the wording and choices understandable and actionable? |

<p align="center">
<img src="../assets/screens/01-welcome.png" width="190" alt="Point welcome visual prototype">
<img src="../assets/screens/02-learning-home.png" width="190" alt="Point home visual prototype">
<img src="../assets/screens/03-scenarios.png" width="190" alt="Point scenario selection visual prototype">
<img src="../assets/screens/04-scenario-question.png" width="190" alt="Point example scenario question visual prototype">
</p>

The age-control value in the home mockup and the research age ranges are not fully aligned. The public description uses the later portfolio's stated 6–12 audience rather than treating the screen's example value as a tested segment. The question screen is an example design artifact; its content has not been presented as expert-validated or ready for use with children.

## Interaction specification

<img src="../assets/process/interaction-wireframe.jpg" width="650" alt="Point annotated interaction sketch">

The sketch connects topic selection, reading/video, scenario choices, explanations, and retry. It adds intended behavior that cannot be inferred from the polished screens alone. No clickable prototype link or native interaction project was found in the supplied folder.

## Visual identity

<img src="../assets/brand/point-logo.png" width="540" alt="Original Point logo exploration in pink and navy">

The brand work explores a compact P mark and a warm palette. The source documents also record changes in visual references, from a game-inspired direction to flatter interface treatment. The archive does not establish that the final palette or typography passed accessibility testing.

## What I would improve next

This is a **retrospective critique**, not completed iteration:

- Clarify the distinction between articles, chapters, and scenarios through user tasks.
- Resolve the age-setting inconsistency and test reading complexity by age band.
- Make answer feedback explain the concept instead of rewarding repeated guessing.
- Check text contrast, target sizes, and audio/video alternatives with the intended users.
- Review sample wording and all embedded media before any learner-facing release.

See [asset provenance](../assets/README.md) for inclusion boundaries.
