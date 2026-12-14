# briteAi

briteAi is a research workspace for examining where AI-assisted clinical trial screening fails. It compares recorded decisions and lets a researcher inspect the cases behind a result. A developing literature tool brings public scientific passages into the same conversation.

![briteAi landing page](docs/screenshots/landing-desktop.png)

The evaluation views below replay a frozen synthetic study. Literature views show real retrieval from ten selected open-access abstracts. Local model drafts remain subject to release controls, and the illustrated synthesis was withheld. These screenshots do not demonstrate clinical validation or live Astra orchestration.

## Application showcase

### Investigate a result

Ask a comparison question and inspect rates with Wilson confidence intervals. The displayed improvement was deliberately planted in the synthetic fixture.

![Synthetic model comparison with confidence intervals](docs/screenshots/comparison-desktop.png)

### Follow the evidence

The evidence canvas connects the chart to its table and individual cases. The draft record preserves scope, configuration details and scientific limitations.

![Evidence canvas with chart, table and case list](docs/screenshots/evidence-explorer-desktop.png)

<details>
<summary>Inspect a case and its draft record</summary>

![Individual synthetic case](docs/screenshots/case-inspection-desktop.png)

![Draft evidence record](docs/screenshots/credibility-record-desktop.png)

</details>

### Inspect scientific literature

Retrieved passages open inside the workspace with their DOI, original-source link and content handle. Matching a passage establishes its identity. Scientific support remains a separate question.

![Original passage and citation provenance](docs/screenshots/citation-inspection-desktop.png)

<details>
<summary>View retrieval and scientific abstention</summary>

The app exposes retrieved sources while withholding an unsupported generated conclusion. The synthetic workflow also declines claims about transfer to an unobserved clinical site.

![Literature retrieval with withheld synthesis](docs/screenshots/literature-retrieval-desktop.png)

![Limits on scientific generalization](docs/screenshots/scientific-abstention-desktop.png)

</details>

<details>
<summary>Explore the website and workspace</summary>

**Workspace**

![Workspace](docs/screenshots/workspace-desktop.png)

**Platform**

![Platform](docs/screenshots/platform-desktop.png)

**Research**

![Research](docs/screenshots/research-desktop.png)

**Transparency**

![Transparency](docs/screenshots/transparency-desktop.png)

**About**

![About](docs/screenshots/about-desktop.png)

**Guide**

![Guide](docs/screenshots/guide-desktop.png)

**Policies**

![Policies](docs/screenshots/policies-desktop.png)

</details>

All showcase images are actual desktop captures at 1920 × 1080. The active interface offers dark appearances only. [Capture details](docs/screenshots/README.md) describe the data and review process.

## Engineering decisions

The scientific engine owns the numerical calculations. The model can propose an interpretation, but application code decides what can be shown. The literature tool resolves source handles against the retrieved context and checks passage identity before displaying citations.

The current workspace has two paths. Evaluation questions use a frozen synthetic replay. Literature questions use a local retrieval service and an experimental Qwen model. Earlier bounded Astra experiments are historical. Live Astra is disabled in the captured build.

```mermaid
flowchart LR
    A[briteAi conversation] --> B[Synthetic evaluation replay]
    A --> C[Scientific literature retrieval]
    B --> D[Deterministic calculations and report checks]
    C --> E[Source passages and local model draft]
    E --> F[Citation checks and release policy]
    D --> G[Inspectable evidence]
    F --> G
```

## What testing revealed

An early explanation template contradicted the recorded decision in 156 of 180 synthetic cases. The original validator accepted all 180. After the fix, the expanded regression suite matched all 180 recorded decisions. Six targeted source mutations were also detected. These checks apply to that fixture and do not establish clinical accuracy.

The literature experiment exposed a different failure. A local model attributed an ophthalmology review's statement to CONSORT-AI, and its own second-pass checker accepted the claim. The release policy now withholds paraphrased conclusions even when that checker approves them. A matching citation proves source identity, not scientific support.

The integration check recorded 204 passing JavaScript tests. Python discovery recorded 72 passes and one skipped test requiring a private historical ledger. All 18 targeted literature and provider checks passed. These are engineering checks; they do not qualify the model scientifically.

## Current limits

The literature corpus contains ten selected abstracts. Question routing uses explicit terms, and independent semantic assessment remains unfinished. The complete verified Astra investigation has not been demonstrated. The LIGHT eligibility-screening feasibility study still needs independent review and reference labeling. No predictions have been collected for that proposed study.

## Availability

This repository contains the public project showcase. The implementation remains in a separate development repository, so cloning this repository will not run the application. The screenshots were captured from the local application without changing its behavior. briteAi is a research prototype with no clinical validation or university endorsement.

The [earlier project overview](docs/previous-overview.md) preserves the original architecture narrative and milestones. [Capture details](docs/screenshots/README.md) explain how the images were produced.

Developed by [Jereme Throckmorton](https://github.com/JeremeNode) with AI-assisted engineering. Numerical outputs and verification behavior are checked in code, and independent scientific review remains necessary.
