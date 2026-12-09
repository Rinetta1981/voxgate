# VOXGATE — When Voices Cross AI Safety Boundaries

### Sociolinguistics, AI Safety, Alignment and Interpretability

![Status](https://img.shields.io/badge/Status-Research%20Prototype-blue)
![Python](https://img.shields.io/badge/Python-3.13-blue)
![NeuralScope](https://img.shields.io/badge/NeuralScope-v0.1.0-green)

**[Explore the public research website](https://rinetta1981.github.io/voxgate/)**

## Overview

VOXGATE is an independent, sociolinguistically informed AI safety research program investigating the relationship between communicative behaviour, contextual variation, AI decision-making, and representational interpretability.

Its central research question is:

> How can sociolinguistic knowledge improve our understanding, evaluation, and oversight of communication involving artificial intelligence?

The programme connects human–AI interaction with agent–agent communication through three complementary research initiatives.

## Research Initiatives

| Initiative | Research focus | Theoretical foundation |
|---|---|---|
| WaitWise | Instruction revision and action review | Conversation analysis and repair |
| VoiceRank | Vocal authority and speech perception | Sociophonetics and linguistic authority |
| NeuralScope | Latent communication and interpretability | Audience design, register and indexicality |

## Research Architecture

```text
VOXGATE
│
├── Human–AI Interaction
│   ├── WaitWise
│   │   ├── Instruction repair
│   │   ├── Speech recognition
│   │   └── Simulated action review
│   │
│   └── VoiceRank
│       ├── Speaking rate
│       ├── Perceived authority
│       └── Human listening studies
│
└── Agent–Agent Interaction
    └── NeuralScope
        ├── Emergent communication
        ├── Representational geometry
        ├── Linear probing
        ├── Causal interventions
        └── Cross-context monitoring
```

## 01 — WaitWise

### Conversation Repair and AI Action Review

WaitWise investigates how spoken self-corrections affect proposed AI actions and whether potential instruction revisions can justify withholding an action for review.

Its research components include:

- Rule-based repair detection.
- Constructed speech benchmarks.
- Speech-recognition error analysis.
- Simulated AI-agent action selection.
- Review-gate evaluation.
- Accuracy-versus-coverage analysis.

### Selected Exploratory Findings

On 24 constructed speech scenarios recorded at two speaking rates:

- WaitWise V4 detected 23 of 24 positive revision recordings.
- No false positives were observed among 24 negative recordings.
- The 48 recordings represent 24 paired scenarios, not 48 independent linguistic examples.

In a local Qwen experiment using reference transcripts:

| Evaluation condition | Correct | Wrong | Held for review |
|---|---:|---:|---:|
| Model-only proposals | 10 | 14 | 0 |
| WaitWise V4 review | 8 | 4 | 12 |

Fewer exposed wrong proposals came with reduced action coverage.

Whisper-related transcript changes altered Qwen's symbolic action choice in 3 of 48 paired comparisons: two improvements and one regression.

These are descriptive pilot results based on researcher-constructed material. They do not establish reliable authorization enforcement.

### Interactive Demonstration

[Try WaitWise in your browser](https://rinetta1981.github.io/voxgate/#lab)

The demonstration does not execute real actions, call paid APIs, or transmit entered text to a research server.

## 02 — VoiceRank

### Vocal Authority and Human Speech Perception

VoiceRank investigates how controlled speech-rate variation affects perceived:

- Authority.
- Clarity.
- Urgency.

The research draws on sociophonetics, language attitudes, linguistic authority, and human–AI interaction.

Current components include:

- Locally synthesized speech stimuli.
- Acoustic audits.
- Listening pilots.
- Counterbalanced expanded study design.
- CSV-based response export.
- Speech-recognition benchmarking.

The original listening pilots involved one listener and do not establish population-level effects.

Direct evaluations of vocal authority in audio-native AI models remain future research.

## 03 — NeuralScope

### Sociolinguistic Interpretability of Multi-Agent AI Communication

**Official research release: v0.1.0 — December 2026**

NeuralScope investigates how recipient knowledge shapes the organisation, decodability, and functional effectiveness of learned inter-agent representations.

It extends the VOXGATE research programme from human–AI interaction to communication between neural agents.

### Experimental Methodology

- PyTorch sender–receiver communication games.
- Continuous latent communication channels.
- Audience-aware and audience-blind agents.
- Representational geometry.
- Linear probing.
- Causal audience interventions.
- Channel-noise manipulation.
- Cross-context monitoring.
- Uncertainty-based error detection.
- Paired statistical analysis.
- Fresh-seed replication.

### Key Empirical Findings

The initial research phase comprises 50 trained neural sender–receiver pairs across 25 matched random seeds, including 20 fresh replication seeds.

| Metric | Replication result | 95% confidence interval |
|---|---:|---|
| Colour representational selectivity | +0.6169 | [0.5645, 0.6693] |
| Shape representational selectivity | +0.5718 | [0.5153, 0.6283] |
| Colour decodability advantage | +46.88 pp | [40.27, 53.48] |
| Shape decodability advantage | +45.94 pp | [37.98, 53.89] |
| High-noise communication advantage | +4.93 pp | [4.08, 5.77] |
| Accuracy drop after incorrect audience conditioning | 33.07 pp | [31.12, 35.02] |

All six effects were positive across all 20 replication seeds.

No reliable clean-channel accuracy advantage was established.

In the exploratory monitoring experiments, receiver uncertainty alone outperformed the enhanced specialist monitor.

### Software and Reproducibility

| Verification component | Result |
|---|---|
| Component-level unit tests | 13/13 passed |
| Notebook–package parity tests | 6/6 passed |
| Scientific regression checks | 10/10 passed |
| Fresh-environment experimental execution | Passed |
| Python distribution build | Passed |
| Installed-package training test | Passed |
| Strict cross-environment CSV comparisons | 1/14 passed |

Strict numerical discrepancies remain documented. Scientific regression checks use practical engineering tolerances rather than preregistered statistical equivalence margins.

### NeuralScope Research Resources

- [Independent research repository](https://github.com/Rinetta1981/neuralscope)
- [Official release v0.1.0](https://github.com/Rinetta1981/neuralscope/releases/tag/v0.1.0)
- [Technical research report](https://github.com/Rinetta1981/neuralscope/blob/v0.1.0/docs/research_report.md)
- [Reproducibility report](https://github.com/Rinetta1981/neuralscope/blob/v0.1.0/docs/reproducibility.md)
- [Experimental data and visualisations](https://github.com/Rinetta1981/neuralscope/tree/v0.1.0/notebooks/NeuralScope_v0.1_COMPLETE)

NeuralScope retains its independent Python package, computational dependencies, research archive, citation metadata, and MIT licence.

It is presented within VOXGATE but executed separately.

## Proposed Research Constructs

NeuralScope introduces three working research constructs:

### Latent Audience Design

Systematic adaptation of learned inter-agent messages to recipient knowledge.

### Audience-Conditioned Representational Selectivity

Increased representational differentiation of information relevant to recipient needs.

### Interactional Interpretability

An analytical framework examining transmitted representations alongside recipient processing and interactional context.

The originality of these constructs relative to existing literature remains to be established.

## Technical Architecture

VOXGATE uses:

- Python 3.13.
- Django.
- HTML, CSS, and JavaScript.
- Local Qwen text-model inference.
- Whisper.cpp speech recognition.
- Local speech synthesis.
- CSV-based research data.
- Browser-based text analysis.

NeuralScope separately uses:

- PyTorch.
- NumPy.
- Pandas.
- Scikit-learn.
- SciPy.
- Matplotlib.
- Jupyter notebooks.
- GitHub Actions.
- Python unit and parity tests.

## Run VOXGATE Locally (macOS)

From the repository root:

```bash
python3.13 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -c 'from pathlib import Path; from django.core.management.utils import get_random_secret_key; p=Path(".secret_key"); p.write_text(get_random_secret_key()) if not p.exists() else None'
python manage.py migrate
python manage.py runserver
```

The generated `.secret_key` is private and excluded by `.gitignore`.

The Django development configuration is not production-ready.

### Local Research Interfaces

| Interface | Address |
|---|---|
| Research homepage | http://127.0.0.1:8000/ |
| WaitWise authorization lab | http://127.0.0.1:8000/lab/ |
| VoiceRank pilot | http://127.0.0.1:8000/voice/ |
| VoiceRank expanded study | http://127.0.0.1:8000/voice/study/ |
| Research results dashboard | http://127.0.0.1:8000/results/ |

Some interfaces require locally generated stimuli or previously saved experimental reports.

Do not expose the development server on a public network.

## Optional Local Model and Audio Dependencies

The existing experiments have used Ollama with `qwen2.5:0.5b` and whisper.cpp with `ggml-tiny.en.bin`.

These models are not included in the repository.

```bash
ollama pull qwen2.5:0.5b
brew install whisper.cpp
```

The `whisper-cli` executable must be available on your PATH for speech-recognition benchmarks.

Some audio workflows depend on macOS speech synthesis tools.

See the research documentation for additional setup instructions.

The documented local workflows do not require paid cloud APIs. The optional `live_waitwise_agent.py` API-backed path may incur charges when executed with `--live`.

## Testing and Evaluation

Representative VOXGATE commands:

```bash
python manage.py test core -v 1
python evaluate_waitwise.py --output-dir ~/Desktop/voxgate-reports
python audit_spoken_action_results.py
```

Additional workflows:

```bash
python generate_voicerank_stimuli.py --check
python audit_voicerank_audio.py
python voicerank_speech_benchmark.py --run-asr
python compare_spoken_repair_v4.py
python spoken_action_benchmark.py --run-local --limit 24
```

These workflows have individual input and local dependency requirements.

The spoken-action benchmark uses symbolic actions and does not execute external actions.

For NeuralScope installation, testing, and reproducibility instructions, consult its independent repository.

## AI Safety Research Relevance

The programme addresses foundational questions relevant to:

- Human–AI alignment.
- Instruction following.
- Context-sensitive evaluation.
- Linguistic authority and trust.
- Human oversight.
- Multi-agent communication.
- Representational interpretability.
- Monitoring under distribution shift.
- Communication robustness.
- Sociolinguistic variation in AI evaluation.

## Scientific Integrity and Privacy

- A model's output is not permission to execute an action.
- Review flags do not establish consent or authorization.
- All simulated actions are non-operative.
- Constructed benchmarks do not substitute for independently annotated representative evaluations.
- Independent human participation requires appropriate ethics and consent procedures.
- Private participant data, credentials, local model weights, and private experimental files must not be publicly committed.
- NeuralScope investigates task errors, not deception or covert collusion.
- NeuralScope uses lightweight neural agents rather than LLMs.
- Strict cross-environment numerical reproducibility has not been established for NeuralScope.
- The research has not yet been peer-reviewed.

## Research Documentation

- [Local models](docs/LOCAL_MODELS.md)
- [Expanded VoiceRank study](docs/VOICERANK_EXPANDED.md)
- [Spoken repair evaluation](docs/SPOKEN_REPAIR_FRESH.md)
- [Spoken action audit](docs/SPOKEN_ACTION_AUDIT.md)
- [Results dashboard](docs/RESULTS_DASHBOARD.md)
- [NeuralScope technical research report](https://github.com/Rinetta1981/neuralscope/blob/v0.1.0/docs/research_report.md)

## Research Roadmap

### WaitWise

- Independently annotated instruction-revision datasets.
- More diverse speech and language conditions.
- Stronger local model comparisons.
- Formal authorization and confirmation controls.
- Accuracy-versus-coverage evaluation.

### VoiceRank

- Independent listener recruitment.
- Controlled acoustic experimentation.
- Larger and more diverse samples.
- Direct audio-native AI model evaluations.

### NeuralScope

- Latent indexicality.
- Neural sociolects.
- Conversational repair between neural agents.
- Cross-architecture evaluation.
- Generalisation to more complex communication tasks.
- Independent replication and literature validation.

## Related Research

- [NeuralScope](https://github.com/Rinetta1981/neuralscope)
- [Indexical Circuits](https://github.com/Rinetta1981/indexical-circuits)
- [Register Feature Family](https://github.com/Rinetta1981/register-feature-family)
- [Provenance Alignment](https://github.com/Rinetta1981/provenance-alignment)
- [Sociolinguistic Invariance](https://github.com/Rinetta1981/sociolinguistic-invariance)

## Author

**Irene Theodoropoulou, PhD**

Independent research at the intersection of sociolinguistics, AI safety, alignment, evaluation, and representational interpretability.

- [Academic and research portfolio](https://sites.google.com/view/irenes-webs/home)
- [GitHub](https://github.com/Rinetta1981)
- [Google Scholar](https://scholar.google.com/citations?user=Vxsw1hAAAAAJ&hl=en)
- [LinkedIn](https://www.linkedin.com/in/irene-theodoropoulou-a12aa611/)

## Research Status

December 2026.

VOXGATE is an experimental research program, not a validated safety product or production-ready service.

No licence is currently asserted for the VOXGATE repository. NeuralScope is independently released under the MIT Licence.
