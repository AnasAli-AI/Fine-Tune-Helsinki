# Egyptian Arabic → English Translator

Fine-tuning of [Helsinki-NLP/opus-mt-ar-en](https://huggingface.co/Helsinki-NLP/opus-mt-ar-en) on an Egyptian Arabic dialogue dataset to improve translation quality for the Egyptian dialect over standard Arabic models.

---

## Setup

```bash
pip install transformers datasets evaluate sacrebleu sentencepiece
```

---

## How to Run

Open `Fine_Tune_Helsinki.ipynb` and run all cells in order.

A GPU is recommended. If running on CPU, set `fp16=False` in the training arguments cell.

After training, use the inference helper at the bottom of the notebook:

```python
translate_egyptian("ماتتحركش!")
# → "Stay still. Don't move!"
```
