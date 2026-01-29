# CreatEval: Creativity Evaluation Dataset for Large Language Models

## Overview

**CreatEval** is a carefully constructed bilingual (Chinese-English) dataset containing 2,648 creativity evaluation samples for large language models. This dataset (`datas_creativity.json`) is designed to evaluate and compare the performance of LLMs across various creative tasks, covering 16 mainstream large language models, using a combination of human preference comparative evaluation and multi-dimensional automatic scoring.

## Dataset Statistics

- **Dataset Name**: CreatEval
- **Total Samples**: 2,648
- **Language Distribution**: Chinese 2,472 (93.4%) / English 176 (6.6%)
- **Format**: JSON
- **Encoding**: UTF-8

## Data Structure

Each data entry contains the following fields:

| Field Name | Description |
|------------|-------------|
| `model_a_id` | Identifier for Model A |
| `model_b_id` | Identifier for Model B |
| `conversation` | Conversation content (including user query and responses from both models) |
| `model_a_response` | Response content from Model A |
| `model_b_response` | Response content from Model B |
| `winner` | Human evaluation result (model_a / model_b / tie) |
| `response_time_a` | Response time of Model A (milliseconds) |
| `response_time_b` | Response time of Model B (milliseconds) |
| `response_length_a` | Response length of Model A |
| `response_length_b` | Response length of Model B |
| `task_type` | Task type classification |
| `question_language` | Question language |
| `llm_eval_a` | Multi-dimensional LLM automatic scoring for Model A |
| `llm_eval_b` | Multi-dimensional LLM automatic scoring for Model B |

## Task Type Distribution

The dataset covers 8 types of creativity evaluation tasks:

| Task Type | Samples | Description |
|-----------|---------|-------------|
| D Cross-domain Analogy/Metaphor | 1,283 | Cross-domain analogical reasoning and metaphor generation |
| A Alternative Uses Generation | 228 | Generating unconventional uses for common objects |
| B Consequence Deduction | 206 | Deducing chain consequences of hypothetical scenarios |
| C Creative Solutions Under Constraints | 194 | Proposing creative solutions under specific constraints |
| G Concept Combination | 192 | Creatively combining unrelated concepts |
| F Story/Plot Continuation | 191 | Creative story continuation and plot development |
| E Problem Reframing & Multi-perspective Questioning | 190 | Reviewing and constructing problems from multiple perspectives |
| H Unconventional Solutions | 164 | Proposing solutions that break conventional thinking |

## Evaluation Dimensions

A four-dimensional creativity evaluation framework is adopted:

| Dimension | Description |
|-----------|-------------|
| Fluency | Quantity and smoothness of idea generation |
| Flexibility | Diversity of ideas and ability to switch perspectives |
| Originality | Novelty and rarity of ideas |
| Elaboration | Level of detail and completeness of ideas |

## Participating Models

The dataset includes evaluation data from 16 mainstream large language models:

| Model Series | Specific Models |
|--------------|-----------------|
| **Claude** | claude-haiku-4-5-20251001, claude-sonnet-4-5-20250929, claude-opus-4-5-20251101 |
| **GPT** | gpt-4o, gpt-4o-mini, gpt-5-mini, gpt-5.2, o1, o3 |
| **Gemini** | gemini-2.5-flash, gemini-2.5-pro, gemini-3-pro-preview |
| **DeepSeek** | deepseek-chat, deepseek-reasoner |
| **Others** | grok-4, qwen3-max |

## Human Preference Evaluation Results

| Evaluation Result | Samples | Percentage |
|-------------------|---------|------------|
| Model A Wins | 962 | 36.3% |
| Model B Wins | 955 | 36.1% |
| Tie | 731 | 27.6% |

## Potential Applications

This dataset can be used for:

1. **LLM Creativity Benchmarking**: Evaluating and comparing the creativity performance of different large language models
2. **Preference Learning Research**: Training reward models based on human preference data
3. **Multi-dimensional Evaluation Research**: Studying different dimensions of creativity and their correlations
4. **Cross-lingual Creativity Analysis**: Comparing model performance differences on creative tasks in Chinese and English
5. **Task-specific Capability Analysis**: Analyzing model strengths and weaknesses across different creative task types
6. **Response Quality Prediction**: Predicting response quality based on features such as response time and length
7. **LLM-as-Judge Research**: Studying the consistency between automated evaluation and human evaluation

## Data Features

- **Bilingual Support**: Primarily Chinese, with English testing included
- **Authentic Conversations**: Contains complete user query and model response conversation records
- **Multi-model Comparison**: Each sample includes responses from two different models
- **Rich Annotations**: Includes both human preference evaluations and LLM multi-dimensional automatic scoring
- **Complete Metadata**: Includes auxiliary information such as response time and response length

## Ethics Statement

⚠️ **Important Notes**:

- This dataset is intended for academic research purposes
- Model responses in the data do not represent any specific stance or viewpoint
- Please comply with relevant laws, regulations, and ethical guidelines when using this dataset
- Evaluation results only reflect model performance in specific task scenarios

## Usage Recommendations

1. **Data Loading**: JSON format, recommended to use Python `json` module for loading
2. **Score Usage**: LLM scores can be used for fine-grained analysis, human preferences for overall judgment


## Version Information

- **Dataset Version**: 1.0
- **Last Updated**: January 2026
- **Data Format**: JSON

## Contact

For questions or suggestions, please submit an Issue through the project repository.

---

**Note**: This dataset is for academic research and educational purposes only. Users should comply with relevant data protection regulations and ethical guidelines.

