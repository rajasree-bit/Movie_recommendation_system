# 🎬 Movie Recommendation System

A content-based Movie Recommendation System built using Python, Streamlit, and Machine Learning.  
The application recommends similar movies based on user selection and displays real-time movie posters using the TMDB API.

---

## 🚀 Live Demo
(Add your deployed Streamlit app link here)

---

## 📌 Features

- Content-based movie recommendation
- Cosine similarity-based matching
- Real-time movie poster fetching using TMDB API
- Interactive web interface using Streamlit
- Clean and simple UI

---

## 🧠 How It Works

1. Movie dataset is preprocessed.
2. Text features are vectorized.
3. Cosine similarity matrix is computed.
4. When a user selects a movie:
   - Top 5 similar movies are retrieved.
   - Posters are fetched using TMDB API.
   - Results are displayed in columns.

---

## 🛠️ Tech Stack

- Python
- Pandas
- NumPy
- Scikit-learn
- Streamlit
- Requests
- TMDB API

---

## 📂 Project Structure

Movie-Recommendation-System/

│
├── app.py  
├── movies.pkl  
├── similarity.pkl  
├── requirements.txt  
└── README.md  

---

## ⚙️ Installation & Run Locally

1. Clone the repository:

git clone https://github.com/your-username/movie-recommendation-system.git  
cd movie-recommendation-system  

2. Create virtual environment (optional but recommended):

python -m venv venv  
venv\Scripts\activate  

3. Install dependencies:

pip install -r requirements.txt  

4. Add your TMDB API key:

Create a .streamlit/secrets.toml file and add:

TMDB_API_KEY="your_api_key_here"

5. Run the app:

streamlit run app.py  

---

## 🔐 API Reference

This project uses The Movie Database (TMDB) API to fetch movie posters and details.

You can get your free API key from:  
https://www.themoviedb.org/settings/api  

---

## 🎯 Future Improvements

- Add movie search autocomplete
- Add movie overview display
- Add rating filter
- Improve UI styling
- Deploy full-stack version

---

## 👩‍💻 Author

Rajasree Chakraborty  
B.Tech Student | Machine Learning Enthusiast
