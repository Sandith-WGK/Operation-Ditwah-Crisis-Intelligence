# Operation Ditwah – Crisis Intelligence Pipeline

**Zuu Crew AI Engineer Essentials | Mini Project 0**  
**Course Module:** Week 01 – Prompt Engineering Essentials  
**Scenario:** Post-Cyclone Ditwah Relief (Sri Lanka)  
**Weight:** 5% of Total Grade

---

## 🎯 The Mission

It is December 2025. Cyclone Ditwah has devastated Sri Lanka. The Disaster Management Center (DMC) is drowning in data. This project engineers a **Crisis Intelligence Pipeline** that is:

1. **Reliable**: Distinguishes real SOS calls from news noise using few-shot learning
2. **Safe**: Proves that the system won't "hallucinate" rescue boats through temperature control
3. **Strategic**: Plans complex logistics when resources are scarce using Chain-of-Thought (CoT) and Tree-of-Thought (ToT)
4. **Efficient**: Rejects spam to save API costs through token economics
5. **Scalable**: Processes a live news feed into a structured Excel database using Pydantic and Pandas

---

## 📁 Project Structure

```
Operation-Ditwah-Crisis-Intelligence/
├── config/                      # Configuration files
│   ├── config.yaml             # Main configuration (providers, defaults, logging)
│   └── models.yaml             # Model mappings per provider and tier
├── data/                       # Input data files
│   ├── Sample Messages.txt     # Mixed messages for classification (Part 1)
│   ├── Scenarios.txt           # Complex scenarios for temperature testing (Part 2)
│   ├── Incidents.txt           # Critical incidents for logistics planning (Part 3)
│   └── News Feed.txt           # Raw news feed for extraction (Part 5)
├── notebooks/                  # Jupyter notebooks for each part
│   ├── 01_few_shot_classifier.ipynb          # Part 1: Few-Shot Classification
│   ├── 02_temperature_stability_test.ipynb   # Part 2: Temperature Experiment
│   ├── 03_logistics_commander.ipynb          # Part 3: CoT & ToT Reasoning
│   ├── 04_budget_keeper_token_economics.ipynb # Part 4: Token Economics
│   └── 05_news_feed_extraction.ipynb         # Part 5: News Feed Pipeline
├── output/                     # Generated output files
│   ├── classified_messages_*.xlsx    # Classified messages (Part 1)
│   └── flood_report.xlsx             # Structured crisis events (Part 5)
├── utils/                      # Core utility modules
│   ├── config_loader.py        # Configuration management
│   ├── llm_client.py           # Unified LLM client abstraction
│   ├── prompts.py              # Centralized prompt templates
│   ├── router.py               # Model routing logic
│   ├── token_utils.py          # Token counting and economics
│   ├── json_utils.py           # JSON extraction and validation
│   └── logging_utils.py        # Pipeline metrics tracking
├── logs/                       # Execution logs
├── pyproject.toml              # Project dependencies and metadata
└── README.md                   # This file
```

---

## 🚀 Installation & Setup

### Prerequisites

- **Python 3.11+** (required)
- **Package Manager**: `uv` (recommended) or `pip`

### 1. Clone or Navigate to Project

```bash
cd Operation-Ditwah-Crisis-Intelligence
```

### 2. Install Dependencies

#### Using `uv` (Recommended)

```bash
uv sync
```

#### Using `pip`

```bash
pip install -r pyproject.toml
# Or install manually:
pip install python-dotenv pydantic jsonschema pandas openpyxl tiktoken openai google-genai groq langchain langchain-openai langchain-google-genai tqdm
```

### 3. Install Jupyter (for running notebooks)

```bash
pip install jupyter ipykernel
# Or with uv:
uv pip install jupyter ipykernel
```

### 4. Configure API Keys

Create a `.env` file in the project root with your API keys:

```env
# OpenAI
OPENAI_API_KEY=your_openai_api_key_here

# Google Gemini
GOOGLE_API_KEY=your_google_api_key_here

# Groq
GROQ_API_KEY=your_groq_api_key_here
```

**Note**: You can use any or all providers. The pipeline supports multiple LLM providers (OpenAI, Google Gemini, Groq) with automatic model routing based on task complexity.

### 5. Verify Configuration

Check `config/models.yaml` to ensure model mappings are correct for your API access level. The configuration supports different model tiers:
- **general**: Fast, cost-effective models for high-volume tasks
- **strong**: High-intelligence models for complex tasks
- **reason**: Specialized reasoning models for CoT/ToT tasks

---

## 📚 Project Components

### Part 1: The "Contract" & Few-Shot Learning (20 Points)

**Problem**: The classifier mistakes "News Reports" for "SOS Calls".

**Solution**: Implements few-shot learning with labeled examples to teach the model correct classification patterns.

**Features**:
- Loads messages from `data/Sample Messages.txt`
- Uses `few_shot.v1` prompt template with 10+ labeled examples
- Classifies messages into: **District**, **Intent** (Rescue/Supply/Info/Other), **Priority** (High/Low/Medium)
- Output contract: `District: [Name] | Intent: [Category] | Priority: [High/Low]`
- Saves results to `output/classified_messages_[provider].xlsx`

**Success Criteria**:
- ✅ "Breaking News: Kelani River level at 9m." → `District: Colombo | Intent: Info | Priority: Low`
- ✅ "We are trapped on the roof with 3 kids!" → `District: None | Intent: Rescue | Priority: High`

**Usage**:
```bash
# Run notebook
jupyter notebook notebooks/01_few_shot_classifier.ipynb
```

---

### Part 2: The Stability Experiment (Temperature Stress Test) (15 Points)

**Concept**: Crisis systems require determinism. This part demonstrates the impact of temperature on model outputs.

**Task**:
- Loads scenarios from `data/Scenarios.txt`
- Runs each scenario **3 times** with `temperature=1.0` (Chaos Mode)
- Runs each scenario **1 time** with `temperature=0.0` (Safe Mode)
- Compares outputs and documents how chaos mode drifts or hallucinates

**Purpose**: Proves that low temperature (0.0) provides deterministic, safe outputs for critical crisis management tasks.

**Usage**:
```bash
jupyter notebook notebooks/02_temperature_stability_test.ipynb
```

---

### Part 3: The Logistics Commander (CoT & ToT) (20 Points)

**Problem**: Limited resources with multiple victims. Need optimal rescue strategy.

**Approach**:

**Step A - CoT (Chain-of-Thought) Scoring**:
- Loads incidents from `data/Incidents.txt`
- Uses `cot_reasoning.v1` prompt template
- Analyzes each incident row by row
- Assigns **Priority Score (1-10)** based on:
  - Base Score: 5
  - +2 if Age > 60 or < 5 (vulnerable)
  - +3 if Need == "Rescue" (Life Threat)
  - +1 if Need == "Insulin/Medicine" (Urgent Medical)

**Step B - ToT (Tree-of-Thought) Strategy**:
- Uses `tot_reasoning.v1` prompt template
- Explores **3 distinct branches**:
  1. **Greedy**: Save highest score first
  2. **Speed**: Save closest first
  3. **Logistics**: Save furthest first
- Considers travel times: Ragama → Ja-Ela (10m), Ja-Ela → Gampaha (40m)
- Selects optimal route to maximize total priority score saved

**Usage**:
```bash
jupyter notebook notebooks/03_logistics_commander.ipynb
```

---

### Part 4: The "Budget Keeper" (Token Economics) (15 Points)

**Problem**: Users forward long chain-spam messages, wasting API tokens.

**Solution**: Implements token-based spam filtering using `utils.token_utils`.

**Logic**:
- Count tokens using `count_messages_tokens()`
- If message > **150 tokens** → Truncate or Summarize using `overflow_summarize.v1` before processing
- Prevents processing of spam messages

**Success Check**: Prints "BLOCKED/TRUNCATED" for spam input.

**Usage**:
```bash
jupyter notebook notebooks/04_budget_keeper_token_economics.ipynb
```

---

### Part 5: The "News Feed" Extraction Pipeline (30 Points)

**Goal**: Convert raw text feed into structured Excel report.

**Process**:

1. **Schema Definition**: Pydantic model `CrisisEvent` with:
   - `district` (Literal: Colombo, Gampaha, Kandy, Kalutara, Galle, ...)
   - `flood_level_meters` (float/None)
   - `victim_count` (int, default=0)
   - `main_need` (str)
   - `status` (Literal: Critical, Warning, Stable)

2. **Extraction**: 
   - Loads lines from `data/News Feed.txt` (30 mixed items)
   - For each line:
     - Extract JSON using `json_extract.v1` prompt
     - Validate using `CrisisEvent.model_validate_json()`
     - If valid → add to list
     - If invalid → skip and log warning

3. **Export**: 
   - Convert valid objects to Pandas DataFrame
   - Save as `output/flood_report.xlsx`

**Usage**:
```bash
jupyter notebook notebooks/05_news_feed_extraction.ipynb
```

---

## 🔧 Utility Modules

### `utils/prompts.py`
Centralized catalog of prompt templates:
- `few_shot.v1`: Few-shot learning with examples
- `cot_reasoning.v1`: Chain-of-Thought reasoning
- `tot_reasoning.v1`: Tree-of-Thought branching
- `json_extract.v1`: JSON extraction with schema
- `overflow_summarize.v1`: Token overflow handling

### `utils/llm_client.py`
Unified LLM client abstraction supporting:
- OpenAI (GPT-4o, GPT-4o-mini, o3-mini)
- Google Gemini (gemini-2.5-flash, gemini-2.5-flash-lite)
- Groq (llama-3.1-8b-instant, llama-3.3-70b-versatile)

### `utils/router.py`
Intelligent model routing:
- Automatically selects appropriate model tier based on prompt technique
- Reasoning techniques (CoT, ToT) → reasoning models
- General techniques → general models

### `utils/token_utils.py`
Token counting and economics:
- Provider-specific encoding (tiktoken)
- Token estimation for messages and context
- Context-fit guards with summarize/truncate strategies

### `utils/json_utils.py`
JSON extraction and validation:
- Safe JSON parsing with repair
- Pydantic schema validation
- Schema formatting for prompts

---

## 📊 Output Files

### `output/classified_messages_[provider].xlsx`
- Columns: `message`, `classification`
- Classification format: `District: [Name] | Intent: [Category] | Priority: [High/Low]`
- Generated by: Part 1

### `output/flood_report.xlsx`
- Structured DataFrame with columns: `district`, `flood_level_meters`, `victim_count`, `main_need`, `status`
- Validated using Pydantic schema
- Generated by: Part 5

### `logs/runs.csv`
- Execution metrics: tokens used, latency, retries, cost estimates
- Generated automatically by `logging_utils.py`

---

## 🎓 Key Concepts Demonstrated

1. **Few-Shot Learning**: Teaching models through examples
2. **Temperature Control**: Ensuring deterministic outputs for safety-critical systems
3. **Chain-of-Thought (CoT)**: Step-by-step reasoning for complex problems
4. **Tree-of-Thought (ToT)**: Exploring multiple solution paths
5. **Token Economics**: Cost optimization through smart filtering
6. **Structured Extraction**: Pydantic validation for reliable data pipelines
7. **Model Routing**: Intelligent selection of models based on task complexity

---

## 🛠️ Configuration

### Model Configuration (`config/models.yaml`)

Configure model tiers per provider:

```yaml
groq:
  general: llama-3.1-8b-instant      # Fast classification
  strong: llama-3.3-70b-versatile    # Complex reasoning
  reason: llama-3.3-70b-versatile    # CoT/ToT tasks

google:
  general: gemini-2.5-flash          # News feed extraction
  strong: gemini-2.5-flash           # Schema validation
  reason: gemini-2.5-flash-lite      # Reasoning tasks
```

### General Configuration (`config/config.yaml`)

Customize:
- Default temperature and max_tokens
- Token management (thresholds, overflow strategy)
- Logging preferences
- Retry and error handling

---

## 🧪 Running the Project

### Option 1: Run All Notebooks Sequentially

```bash
# Start Jupyter
jupyter notebook

# Run notebooks in order:
# 1. notebooks/01_few_shot_classifier.ipynb
# 2. notebooks/02_temperature_stability_test.ipynb
# 3. notebooks/03_logistics_commander.ipynb
# 4. notebooks/04_budget_keeper_token_economics.ipynb
# 5. notebooks/05_news_feed_extraction.ipynb
```

### Option 2: Run Individual Parts

Each notebook is self-contained and can be run independently. Just ensure:
1. Required data files exist in `data/` directory
2. API keys are configured in `.env`
3. Output directory exists (created automatically)

---

## 📝 Notes

- **Rate Limits**: Google API has rate limits (free tier). The pipeline includes automatic cooldowns.
- **Model Availability**: Some models (e.g., llama-3.3-70b) may have limited availability on free tiers. The router falls back gracefully.
- **Token Estimation**: Token counts using `tiktoken` are approximations for non-OpenAI providers but sufficient for filtering.
- **Output Format**: All outputs follow strict contracts to ensure consistency and reliability.

---

## 🔍 Validation & Testing

### Success Criteria Examples

**Part 1**:
- News without immediate threats → Priority: Low
- Life-threatening situations → Priority: High
- Correct district extraction

**Part 2**:
- Temperature=0.0 produces consistent outputs
- Temperature=1.0 shows variability/hallucination

**Part 3**:
- CoT produces logical priority scores
- ToT explores multiple strategies and selects optimal route

**Part 4**:
- Messages >150 tokens are blocked/truncated
- Token counts are logged

**Part 5**:
- Only valid `CrisisEvent` objects saved
- Invalid entries logged with warnings
- Excel file structure matches schema

---

## 📖 References

- **Course**: AI Engineer Essentials - Week 01 – Prompt Engineering Essentials
- **Assignment**: Mini Project 0 - Operation Ditwah
- **Scenario**: Post-Cyclone Ditwah Relief (Sri Lanka), December 2025

---

## 📄 License

This project is part of an educational assignment. All rights reserved.

---

## 👤 Author

**Kulitha Sandith** [GitHub: Sandith-WGK](https://github.com/Sandith-WGK)  
Zuu Crew AI Engineer Essentials Course Participant

---

**Status**: ✅ Project Complete  
**Last Updated**: January 2026
