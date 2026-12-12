# Reframe

> Taking a product that sells badly and rethinking how it is presented: our case is the password manager, seen through the eyes of non-tech users.

![Markdown](https://img.shields.io/badge/Markdown-000000?logo=markdown&logoColor=white)
![Status](https://img.shields.io/badge/status-step%201%20%C2%B7%20in%20progress-orange)
![Epitech](https://img.shields.io/badge/Epitech-Montpellier-0066B3)

## Overview

**Reframe** is a business and innovation project. The brief is to pick a product that has real value but sells poorly, work out why, and find a better way to present it to the right audience.

This repository holds our **Step 1 work: diagnostic and target dossier**. It is documentation only (Markdown files, no code). After comparing seven products, we picked the **password manager**:

- Most people do not use one. Surveys show the main reasons are *"not sure I need one"*, distrust, and the free option built into browsers and phones.
- The market leaders now pitch to companies and "AI agents", not to families.
- Our target is **non-tech people, roughly our parents' generation**, not tech students (who mostly already use one).

The gap we identified: a solution **as easy and reassuring as a paper notebook, as safe as a dedicated manager**, with human help to get started.

## Contents

| Document | What it covers |
|---|---|
| [`docs/01-diagnostic.md`](docs/01-diagnostic.md) | Product shortlist, chosen product, how it is sold today, why it sells badly, target and next steps |
| [`docs/product-choice.md`](docs/product-choice.md) | Decision log: the 7 candidate products compared (price, documented weakness, interview access) and why the password manager won |
| [`docs/competitive-grid.md`](docs/competitive-grid.md) | Three-level competition (other managers, other solutions such as browser/paper/family, and doing nothing), comparison axes, scoring and a positioning map |
| [`docs/secondary-research.md`](docs/secondary-research.md) | Quotes from non-users and their families, key statistics (US, France, international) and four hypotheses to test |
| [`docs/interview-guide.md`](docs/interview-guide.md) | A 19-question guide for 15-20 min interviews with non-tech users, including a Van Westendorp price test |

## Key findings so far

- **The real competitor is not another brand.** It is paper notebooks, memory, reusing the same password, and browser autofill. In France only about 8-10% of people use a password manager (sources in the docs).
- **Control matters more than security** to older users: they fear the cloud and losing access more than being hacked.
- **Adoption goes through a helper.** Often an adult child sets things up, so the buyer and the user may be different people.
- **Complexity kills retention.** Even when installed, the tool gets dropped if it is too hard to use.

These are hypotheses based on secondary research. They still need to be checked in our own interviews.

## Project structure

```
reframe/
├── README.md
└── docs/
    ├── 01-diagnostic.md        # Step 1 diagnostic and target
    ├── product-choice.md       # Why the password manager
    ├── competitive-grid.md     # Competition and positioning
    ├── secondary-research.md   # Quotes, stats and hypotheses
    └── interview-guide.md      # Field interview script
```

## Getting started

There is nothing to install or run. To read the project:

```bash
git clone https://github.com/mathis091/reframe.git
cd reframe
```

Then open the files in `docs/` in any Markdown viewer, or browse them directly on GitHub. A good reading order is: diagnostic, product choice, competitive grid, secondary research, interview guide.

## Roadmap

From the next steps listed in the diagnostic:

- [ ] Interview non-tech users (8-12 interviews, varied profiles)
- [ ] Build the main persona from interview data
- [x] Competitive grid: same product, other solutions, buying nothing (first version done)
- [ ] One-sentence gap: real value vs current offer

## Team

- **mathis091** ([@mathis091](https://github.com/mathis091))
- **Matéo Busalli**

## Context

This is a student project from **Epitech Montpellier** (Bachelor, class of 2028), made for a third-year business and innovation (TBM) module. Statistics and quotes come from public sources linked in each document. Some figures are marked as unverified in the docs and should be checked before being reused.
