# Optimizing Vector Search: Why You Should Flatten Structured Data

This repository contains the code and analysis accompanying the article [Optimizing Vector Search: Why You Should Flatten Structured Data](https://towardsdatascience.com/optimizing-vector-search-why-you-should-flatten-structured-data/).

It demonstrates the performance difference in vector search when embedding raw JSON data versus flattened string representations of the same data.

## Project Structure

- `notebooks/json-flattening-analysis.ipynb`: The main Jupyter Notebook containing data loading, flattening, embedding generation, FAISS indexing, and evaluation (Precision@10, Recall@10, MRR).

## Dataset

The analysis uses the [Amazon ESCI dataset](https://huggingface.co/datasets/milistu/amazon-esci-data) from Hugging Face Datasets to simulate an e-commerce search environment.

## Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com/otereshin/json-flattening-analysis.git
   cd json-flattening-analysis
   ```

2. **Create a virtual environment (optional but recommended):**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows use `venv\Scripts\activate`
   ```

3. **Install the dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the Jupyter Notebook:**
   ```bash
   jupyter notebook notebooks/json-flattening-analysis.ipynb
   ```

## Results

The notebook compares retrieval performance between raw JSON embeddings and flattened text embeddings, evaluated on Precision@10, Recall@10, and MRR.

Converting the structured JSON to natural language text resulted in significant gains on the Amazon ESCI dataset (using `all-MiniLM-L6-v2`):

- **19.1% boost** in Recall@10
- **27.2% boost** in MRR (Mean Reciprocal Rank)
- **19.7% boost** in Precision@10

Flattening the structure provides the embedding model with much cleaner context, removing the noise from JSON syntax (e.g., curly braces, quotes, keys like `product_id`) and producing a denser, more semantic embedding vector.

> **Note:** These results use `all-MiniLM-L6-v2` as the embedding model. The flattening technique itself is model-agnostic and expected to generalize across other sentence-transformer models.

## License

This project is licensed under the Apache License 2.0 - see the [LICENSE](LICENSE) file for details.