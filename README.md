# Persian Sentiment Analysis
## Rule-Based Approach using Hazm

### Overview
A rule-based sentiment analyzer for Persian product reviews, 
built with Hazm NLP toolkit.

### Dataset
- 30 reviews from Digikala (Samsung Galaxy A55)
- 3 classes: positive, negative, neutral
- 10 samples per class

### Results

| Model | Accuracy | Environment |
|-------|----------|-------------|
| Rule-based (Hazm) | 66.7% | CPU |
| Multilingual DistilBERT | 36.7% | CPU |
| ParsBERT | 63.3% | GPU (Colab) |

### Key Findings
- Rule-based approach outperforms multilingual model on CPU
- ParsBERT is binary (positive/negative only — no neutral class)
- Neutral class is the hardest to classify in Persian
- Large Persian BERT models require GPU

### Tools
- Python
- Hazm (Persian NLP toolkit)
- Pandas

### Linguistic Observation
Neutral reviews in Persian often contain factual product 
descriptions without explicit sentiment markers — 
a key challenge for rule-based systems.

### Next Steps
- Expand dataset to 100+ reviews
- Fine-tune ParsBERT on 3-class dataset
- Add neutral class to transformer model

### Author
Gelareh Nazari
PhD in General Linguistics | NLP Researcher
