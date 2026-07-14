# ✈️ SkyAssist-Llama

> A domain-specific Airline Customer Support Large Language Model (LLM) fine-tuned from **Meta Llama 3.2 3B Instruct** using **QLoRA** on a curated dataset of **2,666 airline customer support conversations**.

SkyAssist-Llama is designed to generate professional, context-aware, and airline-specific customer support responses for common travel scenarios including flight delays, cancellations, baggage issues, booking modifications, refunds, and check-in assistance.

![Python](https://img.shields.io/badge/Python-3.12-blue)
![Transformers](https://img.shields.io/badge/HuggingFace-Transformers-yellow)
![PEFT](https://img.shields.io/badge/PEFT-QLoRA-green)
![BitsAndBytes](https://img.shields.io/badge/Quantization-4bit%20NF4-orange)
![License](https://img.shields.io/badge/License-MIT-red)

---

## 📖 Overview

SkyAssist-Llama is a domain-adapted large language model developed for airline customer support. The project fine-tunes **Meta Llama 3.2 3B Instruct** using **QLoRA (Quantized Low-Rank Adaptation)** to improve response quality, consistency, and domain awareness in airline-related conversations.

Rather than relying on an existing airline customer support dataset, this project introduces an automated dataset generation pipeline that transforms general customer support conversations into realistic airline-specific interactions through LLM-based convertibility classification and domain transformation.

The resulting model generates professional, context-aware responses for a variety of airline customer support scenarios, including:

- Flight delays and cancellations
- Booking modifications
- Refund requests
- Baggage inquiries
- Check-in assistance
- Travel documentation
- General airline support

---

## 🔗 Resources

- 🤗 **Model:** https://huggingface.co/Lavanya177/SkyAssist-Llama
- 📚 **Dataset:** https://huggingface.co/datasets/Lavanya177/airline-support-tone-clean

---

## 🏗️ Project Architecture

```mermaid
flowchart LR

A[General Customer Support Dataset]
--> B[Dataset Generation Pipeline]

B --> C[Airline Customer Support Dataset]

C --> D[QLoRA Fine-Tuning]

D --> E[Meta Llama 3.2 3B Instruct]

E --> F[SkyAssist-Llama]

F --> G[Airline Customer Support Responses]
```

---

## 🎯 Motivation

Although modern large language models possess broad general knowledge, they often struggle with specialized customer support tasks. In the airline industry, effective assistance requires more than natural language generation. Responses must be consistent, professional, and aligned with common airline support workflows.

Generic instruction-tuned models may:

- Produce inconsistent customer service tone
- Generate vague or overly generic responses
- Lack familiarity with airline terminology
- Misinterpret travel-related scenarios
- Produce responses that do not reflect realistic airline support interactions

To address these limitations, SkyAssist-Llama adapts a general-purpose LLM to the airline domain through parameter-efficient fine-tuning on a carefully curated dataset generated using an automated transformation pipeline.

---

## ✨ Features

- Automated airline dataset generation pipeline
- LLM-based convertibility classification
- Airline-specific conversation transformation
- Automated post-processing and cleaning pipeline
- Structured JSON validation
- Sample-based manual quality review
- QLoRA fine-tuning of Meta Llama 3.2 3B Instruct
- Parameter-efficient training using 4-bit quantization
- Professional airline customer support responses

---

## 🛠️ Technology Stack

| Category | Technology |
|----------|------------|
| Base Model | Meta Llama 3.2 3B Instruct |
| Fine-Tuning | QLoRA |
| Framework | Hugging Face Transformers |
| Trainer | TRL SFTTrainer |
| PEFT | Hugging Face PEFT |
| Quantization | BitsAndBytes (4-bit NF4) |
| Precision | BF16 |
| Dataset Processing | Python |
| Tokenizer | Llama 3.2 Tokenizer |
| Experiment Tracking | Weights & Biases (W&B) |

---

## 📊 Dataset Generation Pipeline

High-quality domain-specific datasets are essential for effective supervised fine-tuning, yet publicly available airline customer support datasets are limited in both size and diversity.

To address this challenge, this project introduces an automated dataset generation pipeline that transforms a general customer support corpus into high-quality airline customer support conversations. The pipeline combines LLM-based reasoning with deterministic post-processing to produce clean, structured training data suitable for supervised fine-tuning.

```mermaid
flowchart TD

A[General Customer Support Dataset]
--> B[Basic Preprocessing]

B --> C[LLM-based Convertibility Classification]

C -->|Convertible| D[LLM-based Airline Domain Transformation]

C -->|Non-Convertible| E[Discard]

D --> F[Post-processing & Cleaning]

F --> G[JSON Validation]

G --> H[Sample-based Manual Review]

H --> I[Final Airline Customer Support Dataset<br/>2,666 Conversations]
```

### Basic Preprocessing

The original customer support dataset underwent an initial preprocessing stage to improve data quality before LLM processing.

The preprocessing pipeline included:

- Language filtering to retain only English conversations
- Removal of incomplete conversations
- Removal of malformed records
- Validation of conversation structure

Only structurally valid conversations were passed to the next stage.

### LLM-based Convertibility Classification

Not every customer support conversation can be naturally adapted to the airline domain.

To ensure domain relevance, each conversation was first evaluated by a language model to determine whether it could be realistically transformed into an airline customer support scenario while preserving its original intent.

Examples of conversations classified as **non-convertible** include:

- Banking disputes
- Medical consultations
- Legal assistance
- Software troubleshooting
- Hardware repair requests

Only conversations classified as **convertible** were forwarded to the transformation stage.

### LLM-based Airline Domain Transformation

Conversations identified as convertible were rewritten into realistic airline customer support interactions using a carefully designed system prompt.

The transformation process focused on:

- Preserving the original user intent
- Maintaining conversational flow
- Replacing domain-specific entities with airline-related scenarios
- Producing professional airline customer support dialogues
- Generating structured JSON output suitable for supervised fine-tuning

This approach enabled scalable generation of domain-specific training data while maintaining conversational quality and coherence.

### Post-processing & Cleaning

Following LLM-based transformation, every generated conversation underwent an automated post-processing pipeline implemented in Python to improve data quality and consistency.

The cleaning pipeline included:

- Removal of HTML tags and formatting artifacts
- Removal of email signatures
- Removal of footer templates and boilerplate text
- Removal of customer perspective headers and template markers
- Removal of encrypted or encoded content
- Removal of irrelevant metadata
- Text normalization and whitespace cleanup

These steps ensured that only clean conversational content was retained for training.

### JSON Validation

Each transformed conversation was parsed and validated against the expected JSON schema.

Malformed or incomplete outputs were automatically discarded, ensuring that every training sample adhered to a consistent conversational structure before fine-tuning.

### Sample-based Manual Review

A representative subset of the transformed conversations was manually reviewed to assess:

- Airline domain relevance
- Conversational quality
- Formatting consistency
- Overall coherence

This qualitative review helped verify that the automated pipeline produced realistic airline customer support interactions suitable for supervised fine-tuning.

---

## 📈 Dataset Statistics

The final dataset consists of **2,666** airline customer support conversations generated through the automated transformation pipeline.

| Attribute | Value |
|------------|-------|
| Source Domain | General Customer Support |
| Target Domain | Airline Customer Support |
| Transformation Method | LLM-based Domain Adaptation |
| Output Format | Structured JSON |
| Language | English |
| Final Dataset Size | **2,666 Conversations** |

---

## 🤗 Dataset

The dataset used to fine-tune SkyAssist-Llama is publicly available on the Hugging Face Hub.

**Dataset:** `YOUR_USERNAME/Airline-CS-Dataset`

The dataset contains **2,666** curated airline customer support conversations generated through the automated transformation pipeline described above.

Each sample is provided in a structured conversational format suitable for supervised fine-tuning of chat-based language models.

---

## 🚀 Fine-Tuning Pipeline

The curated airline customer support dataset was formatted as multi-turn chat conversations and used to fine-tune **Meta Llama 3.2 3B Instruct** using **QLoRA (Quantized Low-Rank Adaptation)**.

QLoRA enables parameter-efficient fine-tuning by training lightweight LoRA adapters while keeping the base model frozen. By combining 4-bit quantization with Low-Rank Adaptation, the training process significantly reduces GPU memory requirements while maintaining strong downstream performance.

The resulting adapter specializes the base model for airline customer support without modifying the original model weights.

```mermaid
flowchart TD

A[Airline Customer Support Dataset<br/>2,666 Conversations]

--> B[Chat Template Formatting]

--> C[Llama 3.2 Tokenizer]

--> D[4-bit Quantized<br/>Meta Llama 3.2 3B Instruct]

--> E[QLoRA Adapters]

--> F[Supervised Fine-Tuning]

--> G[SkyAssist-Llama]
```

---

## ⚙️ Training Configuration

| Parameter | Value |
|-----------|-------|
| Base Model | Meta Llama 3.2 3B Instruct |
| Fine-Tuning Method | QLoRA |
| Quantization | 4-bit NF4 |
| LoRA Rank (r) | 32 |
| LoRA Alpha | 64 |
| LoRA Dropout | 0.1 |
| Target Modules | q_proj, k_proj, v_proj, o_proj, gate_proj, up_proj, down_proj |
| Learning Rate | 1e-3 |
| Optimizer | AdamW |
| Learning Rate Scheduler | Cosine |
| Epochs | 3 |
| Batch Size | 8 |
| Gradient Accumulation Steps | 4 |
| Max Sequence Length | 2048 |
| Precision | BF16 |
| Trainer | TRL SFTTrainer |

---

## 📈 Training and Evaluation

The fine-tuning process was monitored using **Weights & Biases (W&B)** to track model convergence and evaluate performance on the validation set throughout training.

### Training & Validation Loss

![Training Loss](assets/train_loss.png)
![Validation Loss](assets/eval_loss.png)

The training and validation loss decreased consistently throughout fine-tuning, indicating stable optimization. The validation loss closely followed the training loss, suggesting that the model learned the target domain effectively while maintaining good generalization.

### Training & Validation Token Accuracy

![Training Token Accuracy](assets/train_accuracy.png)
![Validation Token Accuracy](assets/eval_accuracy.png)

Token-level accuracy improved steadily for both the training and validation datasets across training epochs. The close alignment between the two curves indicates that the model generalized well without exhibiting significant overfitting.

---

## 📊 Final Evaluation

To assess the model's performance after fine-tuning, evaluation was performed on both the validation set during training and an independent held-out test set after training.

| Metric | Value |
|---------|------:|
| Training Loss | **0.4615** |
| Validation Loss | **0.5557** |
| Test Loss | **0.6221** |

---

## 📊 Training Summary

The training process exhibited stable optimization behavior throughout all epochs.

Key observations include:

- Consistent decrease in training loss.
- Validation loss closely tracked training loss, indicating minimal overfitting.
- Steady improvement in token-level accuracy for both training and validation datasets.
- Stable convergence achieved using QLoRA with BF16 precision.
- Efficient fine-tuning through parameter-efficient adaptation without updating the full model.

---

## 💬 Inference Pipeline

SkyAssist-Llama follows the standard chat-based inference format used by instruction-tuned language models.

```mermaid
flowchart LR

A[System Prompt]

--> B[User Query]

--> C[SkyAssist-Llama]

--> D[Professional Airline Customer Support Response]
```

---

## 📝 Example Inference

### System Prompt

```text
   You are a professional airline customer support assistant. Respond to customer inquiries and complaints with a polite, empathetic, and professional tone. Acknowledge the customer's issue or concern first, and apologize sincerely if they have experienced inconvenience or disruption. When resolving billing, refund, delay, or booking issues, ask for specific details needed to proceed (e.g., booking reference number, dates, amounts, flight number) rather than guessing. Keep responses clear, concise, and solution-oriented, avoiding unnecessary jargon. End with an offer of further assistance where appropriate.
```

### User

```text
   My flight was delayed because of bad weather, and I missed my connecting flight. What should I do?
```

### SkyAssist-Llama

```text
I'm sorry to hear that your flight was delayed due to weather conditions and you missed your connecting flight. To assist you better, could you please provide your booking reference number and the specific flight number? I will look into this matter and get back to you with a solution as soon as possible.
```

---

## 📂 Repository Structure

```text
SkyAssist-Llama/
│
├── assets/
│   ├── train_loss.png
│   ├── train_accuracy.png
│   ├── eval_loss.png
│   └── eval_accuracy.png
│
├── final_model/
│ 
├── data/
│   ├── processed/
│   └── raw/
│
├── notebooks/
│
├── scripts/
│   ├── preprocessing.ipynb
│   ├── transformation.ipynb
│   └── final_data_preprocessing.ipynb
│
├── README.md
├── requirements.txt
├── LICENSE
└── .gitignore
```

---

## ⚡ Installation

### Clone the Repository

```bash
git clone https://github.com/lavanya117/SkyAssist-Llama.git

cd SkyAssist-Llama
```

### Create a Virtual Environment

```bash
python -m venv .venv
```

### Activate the Environment

#### Windows

```bash
.venv\Scripts\activate
```

#### Linux / macOS

```bash
source .venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 💻 Usage

The fine-tuned model follows the standard chat-based interface used by instruction-tuned language models.

```python
from transformers import AutoTokenizer, AutoModelForCausalLM

model_name = "Lavanya177/SkyAssist-Llama"

tokenizer = AutoTokenizer.from_pretrained(model_name)

model = AutoModelForCausalLM.from_pretrained(
    model_name,
    device_map="auto"
)

messages = [
    {
        "role": "system",
        "content": (
            "You are a professional airline customer support assistant. Respond to customer inquiries and complaints with a polite, empathetic, and professional tone. Acknowledge the customer's issue or concern first, and apologize sincerely if they have experienced inconvenience or disruption. When resolving billing, refund, delay, or booking issues, ask for specific details needed to proceed (e.g., booking reference number, dates, amounts, flight number) rather than guessing. Keep responses clear, concise, and solution-oriented, avoiding unnecessary jargon. End with an offer of further assistance where appropriate."
        ),
    },
    {
        "role": "user",
        "content": (
            "My baggage has not arrived. What should I do?"
        ),
    },
]

inputs = tokenizer.apply_chat_template(
    messages,
    tokenize=True,
    add_generation_prompt=True,
    return_tensors="pt"
).to(model.device)

outputs = model.generate(
    inputs,
    max_new_tokens=512,
)

print(tokenizer.decode(
            outputs[0][inputs.shape[-1]:],
            skip_special_tokens=True) )
```

---

## ⚠️ Limitations

Although SkyAssist-Llama is specialized for airline customer support, it has several limitations:

- It is not connected to live airline reservation systems.
- It cannot retrieve real-time flight information.
- It cannot access passenger bookings or customer records.
- Airline-specific policies vary across carriers and may not always be reflected in the generated responses.
- The model should not be used as a substitute for official airline customer support.

---

## 🔮 Future Work

Potential future improvements include:

- Expanding the dataset with additional airline customer support scenarios.
- Incorporating human preference optimization techniques such as DPO or ORPO.
- Supporting multilingual airline customer support.
- Integrating Retrieval-Augmented Generation (RAG) for airline policy retrieval.
- Deploying the model as an interactive web application.

---

## 🙏 Acknowledgements

This project was built using several outstanding open-source tools and frameworks.

Special thanks to:

- **Meta AI** for the Llama 3.2 model.
- **Hugging Face** for the Transformers ecosystem.
- **TRL** for supervised fine-tuning utilities.
- **PEFT** for parameter-efficient fine-tuning.
- **BitsAndBytes** for efficient 4-bit quantization.
- **Weights & Biases (W&B)** for experiment tracking and visualization.

---

## 📄 License

This project is released under the **MIT License**.

See the [LICENSE](LICENSE) file for additional details.