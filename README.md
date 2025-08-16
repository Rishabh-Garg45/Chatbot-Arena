# Fine-Tuning LLMs for Human Preference Prediction

## 📌 Overview
This project focuses on **fine-tuning large language models (LLMs)** for the task of **Human preference prediction**.  
By combining **parameter-efficient fine-tuning (PEFT)**, **distillation**, and **cascaded ensemble inference**, the system achieves strong multilingual performance while maintaining computational efficiency.  

This work was completed as part of the **Natural Language Processing (Extended)** course.  

---

## 🚀 Key Contributions
- **Efficient Fine-Tuning**  
  - Fine-tuned **compact student models**: `Gemma2-9B`, `Qwen2.5-14B`.  
  - Used **PEFT with QLoRA** to enable efficient training on limited hardware.  

- **Distillation from Larger Models**  
  - Distilled knowledge from **Llama-3.3-70B** and **Qwen2.5-72B** teacher models.  
  - Applied **4-bit quantization** for reduced memory footprint.  
  - Extended context window to **2500 tokens** for handling longer conversations.  

- **Optimized Inference Strategy**  
  - Developed a **cascaded ensemble design**:  
    - **Qwen2.5-14B-Instruct** as the **primary classifier**.  
    - **Selective fallback to Gemma2-9B** on **low-confidence predictions**.  
  - Improved **multilingual robustness** and ensured better handling of ambiguous cases.  

---

## 🛠️ Tech Stack
- **Models**: Qwen2.5-14B, Qwen2.5-72B, Gemma2-9B, Llama-3.3-70B  
- **Fine-tuning**: PEFT, QLoRA 
- **Quantization**: 4-bit QLoRA  
- **Languages**: Python, PyTorch  
