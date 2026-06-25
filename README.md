# 🎬 Movie Recommender System

A content-based Movie Recommender System built using Machine Learning and Streamlit. The application suggests movies similar to a selected movie by analyzing movie metadata and calculating similarity scores using Natural Language Processing techniques.

## 🚀 Live Demo

🔗 **Try the App Here:**  
[[[Click to open the app](https://huggingface.co/spaces/heyvishallll/Movie-recommender-system)]]


---

## 📌 Project Overview

This project recommends movies based on the user's selected movie. It uses a content-based recommendation approach where movie features such as genres, keywords, cast, crew, and overview are combined and transformed into vectors. Cosine similarity is then used to identify movies with similar content.

---

## ✨ Features

- 🎥 Recommend 5 similar movies instantly
- 🖼️ Fetch movie posters dynamically using TMDB API
- ⚡ Interactive Streamlit web application
- 🔍 Content-Based Recommendation Engine
- 🎬 Simple and user-friendly interface

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-Learn
- Streamlit
- TMDB API
- Pickle

---


## ⚙️ How It Works

### 1. Data Collection

Movie metadata is collected from the TMDB dataset.

### 2. Data Preprocessing

The following features are extracted and combined:

- Genres
- Keywords
- Cast
- Crew
- Movie Overview

### 3. Feature Engineering

A "tags" column is created by combining relevant movie information.

### 4. Vectorization

Count Vectorizer is used to convert text into numerical vectors.

```python
from sklearn.feature_extraction.text import CountVectorizer
```

### 5. Similarity Calculation

Cosine Similarity is used to measure similarity between movies.

```python
from sklearn.metrics.pairwise import cosine_similarity
```

### 6. Recommendation

When a user selects a movie:

- Find the movie index
- Calculate similarity scores
- Sort movies by similarity
- Return top 5 recommendations

---

## 🚀 Installation

### Clone the Repository

```bash
git clone https://github.com/your-username/movie-recommender-system.git
```

### Navigate to Project Directory

```bash
cd movie-recommender-system
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run the Application

```bash
streamlit run app.py
```

---

## 📊 Recommendation Pipeline

```text
Movie Selected
        │
        ▼
Find Movie Index
        │
        ▼
Calculate Similarity Scores
        │
        ▼
Sort Movies by Similarity
        │
        ▼
Fetch Posters Using TMDB API
        │
        ▼
Display Top 5 Recommendations
```

---

## 🔮 Future Improvements

- Add Hybrid Recommendation System
- User Authentication
- Movie Search Functionality
- Genre-Based Filtering
- Personalized Recommendations
- Improved UI/UX

---

## 📚 Learning Outcomes

Through this project, I gained hands-on experience with:

- Content-Based Recommendation Systems
- Natural Language Processing
- Feature Engineering
- Cosine Similarity
- Streamlit Deployment
- API Integration
- Model Serialization using Pickle


---

## ⭐ If you found this project useful, consider giving it a star!
