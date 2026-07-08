# 🎬 Smart Movie Recommender

An intelligent movie recommendation system that suggests movies based on user preferences using machine learning techniques like **content-based filtering and similarity scoring**.

---

## 🚀 Features

* 🎥 Recommend movies based on selected movie
* 🔍 Search movies instantly
* 🧠 Uses similarity algorithms for accurate recommendations
* ⚡ Fast and lightweight system
* 🎯 Clean UI for easy interaction

---

## 🧠 Tech Stack

* **Python**
* **Pandas / NumPy**
* **Scikit-learn**
* **Streamlit (UI)**
* **Pickle (Model storage)**

---

## 📂 Project Structure

```bash
SmartMovieRecommender/
│
├── app.py
├── main.py
├── movies.pkl
├── similarity.pkl
├── requirements.txt
├── README.md
```

---

## ⚙️ Installation

```bash
git clone https://github.com/yashpandey-CSE/SmartMovieRecommender.git
cd SmartMovieRecommender

python -m venv .venv
.venv\Scripts\activate   # Windows

pip install -r requirements.txt
```

---

## ▶️ Run the App

```bash
streamlit run app.py
```

---

## 🔄 How It Works

```text
User selects a movie
        ↓
Movie features extracted (genres, cast, keywords)
        ↓
Converted into vectors
        ↓
Cosine similarity applied
        ↓
Top similar movies recommended
```

👉 Content-based systems work by comparing movie features and recommending similar ones

---

## 💡 Example

Input:
👉 "Inception"

Output:
👉 Interstellar
👉 The Prestige
👉 Shutter Island

---

## 📊 ML Concept Used

* Content-Based Filtering
* Cosine Similarity
* Feature Engineering

---

## 🎯 Use Cases

* 🎬 Movie recommendation apps
* 📚 Learning ML concepts
* 🎓 College projects
* 🤖 Beginner AI systems

---

## ⚠️ Requirements

* Python 3.8+
* Basic ML libraries

---

## 📌 Future Improvements

* Hybrid recommendation system
* User login & personalization
* Integration with TMDB API
* Add posters & ratings

---

## 🤝 Contributing

Feel free to fork and contribute 🚀

---

## ⭐ Support

If you like this project, give it a ⭐ on GitHub!
