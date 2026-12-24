# Museum Swiss Presentation

[中文说明](README.zh-CN.md)

**An evidence-led PowerPoint design skill for cultural heritage, museums, and exhibitions.**

Use it to present project scope, heritage significance, exhibition plans, and review decisions on a consistent Swiss editorial grid. The repository includes English and Chinese skills, each with a 12-slide editable deck.

| Version | Skill instructions | Editable template |
| --- | --- | --- |
| English | [SKILL.md](skills/museum-swiss-presentation-en/SKILL.md) | [PowerPoint](skills/museum-swiss-presentation-en/assets/template.pptx) |
| 中文 | [SKILL.md](skills/museum-swiss-presentation-zh/SKILL.md) | [PowerPoint](skills/museum-swiss-presentation-zh/assets/template.pptx) |

## Showcase

These previews come from the English PowerPoint. The imagery and project scenarios are illustrative. The bronze cover detail is AI-generated.

| 01 · Cover | 02 · Values and evidence | 03 · Impact assessment |
| --- | --- | --- |
| [![Cover with title, bronze detail and presenter information](examples/en-cover.jpg)](examples/en-cover.jpg) | [![Heritage values linked to attributes and evidence](examples/en-evidence.jpg)](examples/en-evidence.jpg) | [![Impact assessment table with activities and mitigation measures](examples/en-impact.jpg)](examples/en-impact.jpg) |

## What it is for

- Heritage research and briefings on significance, attributes, evidence, and spatial scope.
- Museum and exhibition planning, including permanent displays and public engagement.
- Options appraisal, impact assessment, implementation reviews, and decisions.

## Design language

The 16:9 slides use a **12-column grid** on a 1280 × 720 design canvas. Inner pages align the section number, title, source notes, and summary band across layouts. The 24 px two-part navy mark beside the title identifies the chapter header.

| Colour | Value | Use |
| --- | --- | --- |
| Navy | `#101B42` | Titles, section mark, and summary bands |
| Cool paper | `#F2F4F6` | Slide background |
| Blue grey | `#E1E6EE` | Diagram nodes and secondary surfaces |
| Amber | `#D9822B` | Bullets and timeline milestones |

## How the skill works

1. Identify what the audience needs to understand or decide on each slide.
2. Choose the layout that makes the relationship visible. Use an evidence chain for significance, a tree for classification, a matrix for comparison, and a timeline for delivery.
3. Replace the sample content with project material. Connect value judgments to attributes and sources. Mark diagrams without scale and identify gaps in assessment evidence.
4. Keep text, diagrams, and tables editable. Render the deck and inspect line breaks, image crops, source notes, and alignment.

## Get started

Download a PowerPoint from the table above and duplicate the slides you need. To use the skill in Codex, install the complete language folder, including its `assets/` directory, in your Codex skills directory.

```text
Use $museum-swiss-presentation-en to prepare an eight-slide museum project review. Use the supplied site plan for spatial scope, map each heritage value to its evidence, and close with the decisions requested.
```

## Repository structure

- [`skills/museum-swiss-presentation-en/`](skills/museum-swiss-presentation-en) and [`skills/museum-swiss-presentation-zh/`](skills/museum-swiss-presentation-zh) contain the installable language versions and their PowerPoint assets.
- [`examples/`](examples) contains slide previews rendered from the two decks.
