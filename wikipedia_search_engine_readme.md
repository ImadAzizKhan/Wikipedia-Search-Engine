# Wikipedia Search Engine (Information Retrieval)

A self-contained Information Retrieval project built in Python that crawls Wikipedia articles, preprocesses the text, and ranks search results using **TF-IDF** and **cosine similarity**.

## Features

* **Custom Wikipedia Crawler:** Two crawler versions (`v1` and `v2`) starting from 15 seed topics and categories to collect a large corpus of Wikipedia articles.
* **Text Preprocessing:** Cleans and tokenizes raw article text using NLTK.
* **Vector Space Ranking:** Indexes documents with TF-IDF and retrieves the most relevant articles for a query via cosine similarity.

## Generated Files

You do **not** need any pre-existing data files to run this project. Executing the notebook will automatically generate:

* `articles_v1.csv`
* `articles_v2.csv`
* `articles_clean_v2.csv`

## Setup & Usage

1. Clone the repository:

   ```bash
   git clone https://github.com/ImadAzizKhan/wikipedia-search-engine.git
   cd wikipedia-search-engine
   ```

2. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Open and run the Jupyter notebook:

   ```bash
   jupyter notebook <your-notebook-name>.ipynb
   ```

   Run the cells in order to crawl the data, clean it, build the TF-IDF index, and test search queries.