<img src="./assets/ai-network.svg" width="100%" alt="Nitin — AI/ML Engineering and Natural Language Processing">

I’m a computer science student focused on **machine learning and natural language processing**. I build tools that help people trace a news claim to its source, find answers in code and connect data across scientific tables.

### Selected projects

**[TruthLens](https://github.com/nitin123-hue/TruthLens) · News classification and claim verification**

I built a news analyzer that searches published fact-checks and highlights the phrases behind a model’s prediction. I indexed 88,666 reviews in SQLite and compared three classifiers using TF-IDF features.

My linear SVM reached **95.37% accuracy on held-out WELFake articles** and **44.43% on short LIAR claims**. That gap is why TruthLens bases its verdict on sources and shows the writing-style prediction separately.

[See the demo](https://github.com/nitin123-hue/TruthLens#one-claim-three-outcomes) · [Browse the code](https://github.com/nitin123-hue/TruthLens/tree/main/app) · [Review model results](https://github.com/nitin123-hue/TruthLens#machine-learning-results)

**AI Repository Doctor · Retrieval-augmented generation (RAG)**

Aakash Gulia and I built a debugging assistant that retrieves relevant code from ChromaDB so a language model can answer questions about a repository. It also uses Git history to identify which functions changed and which tests to run.

In our sample store, you can ask *“Does the HOLIDAY25 discount change the amount used to calculate tax?”* and check the answer against the order service.

**MatGraph Extractor · Materials informatics**

Our team built a tool that connects a material’s composition in one scientific table to its measured properties in another. I worked on the SQLite database, the interactive knowledge graph and the Streamlit dashboard. In the demo, you can search for a titanium alloy and trace its yield strength back to the table that reported it.

**Résumé matching · Natural language processing**

I built a Python tool that compares résumés with job descriptions. It extracts skills, measures text similarity with TF-IDF and Word2Vec, and shows the evidence behind each match.

For example, the tool recognizes **K8s** and **Kubernetes** as the same skill before scoring a match.

**[Online Coding Platform](https://github.com/nitin123-hue/Online-Coding-Platform) · Programming practice**

I built a React and FastAPI app where learners write code in the browser, test it against examples and submit it for grading. Each submission runs seven checks, including a generated case. Learners can ask for a hint, review past attempts and compete in weekly contests.

[Browse the editor](https://github.com/nitin123-hue/Online-Coding-Platform/blob/main/src/components/Workspace.tsx) · [See how grading works](https://github.com/nitin123-hue/Online-Coding-Platform/blob/main/server/judge.py)

### ML toolkit

**Data analysis** &nbsp; `Python` `NumPy` `pandas`  
**Modeling** &nbsp; `scikit-learn` `PyTorch` `Logistic regression` `Linear SVM`  
**NLP** &nbsp; `TF-IDF` `Word2Vec` `Cosine similarity`  
**Retrieval** &nbsp; `Embeddings` `ChromaDB` `RAG`  
**Evaluation** &nbsp; `Precision` `Recall` `F1 score`

---

[Explore my public repositories ↗](https://github.com/nitin123-hue?tab=repositories)
