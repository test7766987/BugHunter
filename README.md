# BugHunter

## Overview

BugChaser is a novel bug-aware automated GUI testing approach that leverages Large Language Models (LLMs) and Retrieval-Augmented Generation (RAG) to generate exploration paths guided by bug reports from similar applications. This method aims to improve bug detection efficiency by dynamically adapting the testing process to target bug-prone paths rather than focusing solely on coverage.

The following is the overview structure of BugChaser:

![](./assets/overview.png)

## Key Features

- Bug Knowledge Base: Construct a high-quality bug knowledge base from historical bug reports.
- Two-Stage Retrieval: Use a two-stage retrieval process to retrieve relevant bug reports.
- Path Generation: Generate test paths based on bug reports from similar applications.
- Local and Global Path Planning: Handle functional and UI design differences between applications.
- Efficient Bug Detection: Improve bug detection efficiency by targeting bug-prone paths.

## Modules

1. Knowledge Base Construction
   Extract information from open-source applications and their bug reports.
   Map bug reports to Activity Transition Graphs (ATG) to form a structured knowledge base.
2. Similar Bug Retrieval
   Use a two-stage retrieval process to identify relevant bug reports.
   Construct a test cognition graph that maps bug reports from similar applications to the target application's ATG.
3. Bug-Enhanced Path Generation
   Annotate GUI screenshots to help LLMs accurately interpret GUI elements.
   Use local and global path planning to adapt bug-triggering steps to the target application's specific GUI layout.

## Implementation

BugChaser is implemented as a fully automated GUI testing tool that utilizes GPT-4 Vision for text and visual information processing, UIAutomator for GUI view hierarchy extraction, and BCEmbedding for similarity search and matching. The system is built on VirtualBox, Python pyvbox, and Android Debug Bridge (ADB).

## Experiments

### Research Questions

- RQ1: Evaluate BugChaser's effectiveness in detecting bugs and achieving test coverage, comparing it with common and state-of-the-art baseline methods.
- RQ2: Conduct an ablation study to assess the contribution of each submodule to coverage and bug detection performance.
- RQ3: Evaluate BugChaser's practicality by automatically exploring apps on Google Play and detecting previously unseen bugs.

### Dataset

- RQ1 & RQ2: 71 applications and 121 bugs from [Themis benchmark](https://github.com/the-themis-benchmarks/home) and [F-Droid](https://f-droid.org/).
- RQ3: 237 popular applications randomly selected from Google Play.

### Baseline Methods

Includes 16 common and state-of-the-art automated GUI testing techniques, categorized into random/rule-based, model-based, and learning-based approaches.

### Results

#### Bug Detection Performance (RQ1)

BugChaser detected 121 bugs across 71 applications, achieving a recall rate of 64%, which is 20% higher than the best baseline method (GPTDroid).
It achieved 53% activity coverage and 52% code coverage, comparable to the best baseline.

#### Ablation Study (RQ2)

Removing the similar bug retrieval module and the enhanced path generation module reduced bug detection recall by 50% and 51%, respectively.

#### Practicality (RQ3)

BugChaser detected 49 new crash bugs in 273 applications on Google Play, of which 33 have been fixed, 9 confirmed by developers, and 7 pending feedback.

## Quick Start

Create your Python environment:

```
conda create -n BugChaser python=3.10 -y
conda activate BugChaser
```

Install required packages:

```
pip install requirements.txt
```

To run BugChaser, you should:

1. Change your paths in `src/config.ini`
2. Run `python main.py`

## Acknowledgments

For more details, please refer to the full paper.
