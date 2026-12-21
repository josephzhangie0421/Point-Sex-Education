# AI opportunity assessment — unbuilt retrospective proposal

[← Portfolio](../README.md)

**Written for this case study in December 2026. This is not a feature Point built, shipped, or tested.** The original notes mention possible algorithms and AI-assisted image tools, and label part of a SWOT as AI-written. They do not evidence model integration, a recommendation system, retrieval, or a chatbot.

## Product question

Could AI help an adult content editor prepare age-appropriate lesson drafts without compromising factual accuracy, source traceability, or the clarity of sensitive educational content?

This is a bounded opportunity to assess, not a reason to add AI to the child-facing prototype. The first comparison should be against a manual, template-based workflow.

## Proposed scope

| Option | Potential value | Main constraint | Initial decision |
|---|---|---|---|
| Manual templates and approved content | Predictable structure and review | Editing effort | Baseline to measure |
| AI draft assistance for adult editors | Faster first drafts and simpler wording | Unsupported claims and meaning changes | Consider only as an internal, human-reviewed experiment |
| Direct child-facing generative chat | Flexible questions | Unbounded responses on sensitive topics and personal disclosures | Outside the proposed initial scope |
| Personalized recommendations | Potentially relevant sequence | Need, data requirements, and benefit are unproven | Validate simpler topic/age navigation first |

## Evaluation before implementation

Use a small, expert-reviewed reference set with known topic, intended reading level, and approved source material. Do not use private interviews or children's personal information as prompts.

| Dimension | Evaluation approach |
|---|---|
| Source fidelity | Check every substantive claim against approved source passages |
| Meaning preservation | Compare the simplified draft with the source for omissions and distortions |
| Suitability | Human review for reading level, tone, inclusion, and age relevance |
| Failure behavior | Test missing, contradictory, or insufficient source material; require an editor-visible limitation |
| Workflow value | Compare total editing and review time against the manual baseline |

The release gate would require approved content and traceable review before any material reaches a learner. Model choice, system architecture, numerical acceptance thresholds, costs, and achieved improvements are **not specified as facts** because no experiment or implementation exists.

The PM lesson is to define a concrete user and workflow, compare AI with a simpler baseline, and make measurable quality requirements part of the product decision.
