
# Assignment 3 – Encoding and Positional Encoding

## 1. Aim
To implement word embeddings and sinusoidal positional encoding using NumPy and understand how Transformers identify word positions.

## 2. Technologies Used
- Python
- NumPy
- VS Code

## 3. Concepts Used
- Word Embeddings
- Positional Encoding
- Sine and Cosine Functions
- Transformer Architecture
- Vector Addition

## 4. Given Input
**Sentence:** "The dog chases the cat"

- Number of tokens: 5
- Model dimension (`d_model`): 5
- Sample word embeddings are used.

## 5. Implementation
- Create sample word embedding vectors.
- Calculate positional encoding using sine and cosine functions.
- Add positional encoding to word embeddings.
- Display the final encoding matrix.

## 6. Formula

**Positional Encoding:**

PE(pos, 2i) = sin(pos / 10000^(2i/d_model))

PE(pos, 2i+1) = cos(pos / 10000^(2i/d_model))

**Final Encoding:**

X = Embedding + Positional Encoding

## 7. How to Run

**Step 1:** Install NumPy

```bash
pip install numpy
```

**Step 2:** Run the Python file

```bash
python main.py
```

## 8. Expected Output
- Word Embeddings
- Positional Encoding Values
- Final Encoding Matrix

## 9. Conclusion
Successfully implemented word embeddings and positional encoding using NumPy. Understood how positional information is added to word embeddings to help Transformers identify the order of tokens in a sentence.
