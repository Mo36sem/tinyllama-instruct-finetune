# Fine-Tuning TinyLlama-1.1B-Chat on databricks-dolly-15k

This project demonstrates the fine-tuning of the open-source language model **TinyLlama/TinyLlama-1.1B-Chat** using the **`databricks/databricks-dolly-15k`** instruction dataset. The goal is to enhance the model’s ability to follow user instructions in a conversational format using limited computational resources.

---

## 📌 Model Selection

- **Model:** `TinyLlama/TinyLlama-1.1B-Chat`
- Chosen for its lightweight architecture, ideal for Google Colab.
- Chat-tuned model designed for instruction-following tasks.

---

## 📚 Dataset

- **Dataset:** `databricks/databricks-dolly-15k`
- Contains 15,000 human-written instruction-response pairs.
- A subset of 1,000 examples was used to fit Colab memory.
- Data formatted into a chat-style prompt-response format expected by the model.

---

## ⚙️ Training Configuration

- **Method:** 4-bit quantization using `bitsandbytes`
- **Quantization Settings:**
  - `load_in_4bit=True`
  - `bnb_4bit_compute_dtype=torch.float16`
  - `bnb_4bit_quant_type="nf4"`
  - `bnb_4bit_use_double_quant=True`
- **Trainer:** HuggingFace `Trainer` API
- **Epochs:** 1 (112 training steps)
- **Loss:** Final training loss ≈ 0.7021
- **Batching:** Batch size & gradient accumulation auto-adjusted for GPU RAM

---

## 🖥️ Compute Used

- **Environment:** Google Colab
- **GPU:** NVIDIA T4 / V100 (depending on runtime)
- **Efficiency:** 4-bit QLoRA enabled full fine-tuning with minimal memory

---

## 📊 Results

- Training completed successfully on subset.
- Final loss: **~0.7021**
- Evaluation was conducted on 50 held-out prompts with max 60 generated tokens.
- Model showed noticeable improvement in response quality and instruction alignment.

---

## 🔗 References

- [TinyLlama Model Card](https://huggingface.co/TinyLlama/TinyLlama-1.1B-Chat)
- [Databricks Dolly Dataset](https://huggingface.co/datasets/databricks/databricks-dolly-15k)
