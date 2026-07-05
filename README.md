# 🎬 NLP-Based Movie Recommender AI System

An AI-powered **Content-Based Movie Recommendation System** built using **Natural Language Processing (NLP)**, **TF-IDF Vectorization**, and **Cosine Similarity**. The application recommends movies based on textual similarity by analyzing movie metadata such as overviews, genres, keywords, cast, and crew. It also integrates the **TMDB API** to display movie posters and additional information in real time through an interactive **Streamlit** web interface.

---

## 🚀 Features

* 🎥 Content-based movie recommendation system
* 🧠 Natural Language Processing (NLP) for feature extraction
* 📊 TF-IDF Vectorization for text representation
* 📐 Cosine Similarity for finding similar movies
* 🌐 TMDB API integration for movie posters and metadata
* ⚡ Interactive and responsive UI built with Streamlit
* 🔍 Instant movie search and recommendations
* 📦 Pre-trained recommendation model using serialized pickle files

---

## 🛠️ Tech Stack

| Technology        | Purpose               |
| ----------------- | --------------------- |
| Python            | Programming Language  |
| NLP               | Text Processing       |
| TF-IDF Vectorizer | Feature Extraction    |
| Cosine Similarity | Recommendation Engine |
| Streamlit         | Web Application       |
| TMDB API          | Movie Data & Posters  |
| Pandas            | Data Manipulation     |
| NumPy             | Numerical Computing   |
| Scikit-learn      | Machine Learning      |

---

## 📂 Project Structure

```text
TMDBMOVIE/
│── app.py                 # Streamlit application
│── main.py                # Core recommendation logic
│── df.pkl                 # Processed movie dataset
│── indices.pkl            # Movie index mapping
│── tfidf.pkl              # Saved TF-IDF Vectorizer
│── tfidf_matrix.pkl       # TF-IDF feature matrix
│── requirements.txt       # Project dependencies
│── runtime.txt            # Python runtime version
│── README.md              # Project documentation
```

---

## ⚙️ Installation

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/<your-username>/<repository-name>.git
cd <repository-name>
```

### 2️⃣ Create a Virtual Environment

#### Windows

```bash
python -m venv .venv
.venv\Scripts\activate
```

#### Linux/macOS

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 🔑 Configure TMDB API

Create a `.env` file in the project root and add your TMDB API key:

```env
TMDB_API_KEY=YOUR_TMDB_API_KEY
```

---

## ▶️ Run the Application

```bash
streamlit run app.py
```

The application will start locally and open in your default web browser.

---

## 🧠 How It Works

1. Movie metadata is cleaned and combined into a single textual feature.
2. The text is transformed into numerical vectors using the **TF-IDF Vectorizer**.
3. **Cosine Similarity** computes similarity scores between movies.
4. When a user selects a movie, the system retrieves the most similar movies.
5. The **TMDB API** fetches posters and additional movie information for display in the Streamlit interface.

---

## 📋 Requirements

* Python 3.11+ (Recommended)
* Streamlit
* FastAPI
* Pandas
* NumPy
* Scikit-learn
* HTTPX
* Python-dotenv

Install all dependencies using:

```bash
pip install -r requirements.txt
```

---

## 🔮 Future Improvements

* Hybrid recommendation system
* User authentication
* Personalized recommendations
* Genre and language filters
* Movie trailers integration
* User ratings and watchlist
* Deployment on Streamlit Community Cloud

---

## 🤝 Contributing

Contributions are welcome! Feel free to fork the repository, create a feature branch, and submit a pull request with improvements or bug fixes.

---

## 📜 License

This project is intended for educational and portfolio purposes. Feel free to use and modify it with proper attribution.

---

## 👨‍💻 Author

**Yash Pandey**

If you found this project helpful, consider giving it a ⭐ on GitHub!
