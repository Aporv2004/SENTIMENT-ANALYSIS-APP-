# Sentiment Analysis Web App

An AI-powered web application that classifies user-entered text as **Positive**, **Negative**, or **Neutral** in real-time. The application utilizes a trained Naïve Bayes classifier built entirely in Python using `scikit-learn` and deployed seamlessly via a Flask API backend. 

## Features
- **Machine Learning Analysis:** Built atop a powerful Naïve Bayes pipeline utilizing TF-IDF vectorization. 
- **Modern UI/UX:** A sleek, glass-morphism designed frontend written in pure HTML, CSS, and dynamic JavaScript.
- **Micro-Animations:** Beautiful state transitions, glowing dynamic backgrounds, and confidence percentage bars.
- **RESTful API:** Predicts text sentiment probabilities on-the-fly without page reloads.

## Tech Stack
- **Python** | **Scikit-learn** | **Flask**
- **HTML5** | **CSS3** | **Vanilla JavaScript**

## Local Development Setup
1. Clone the repository to your local machine:
```bash
git clone https://github.com/Aporv2004/SENTIMENT-ANALYSIS-APP-.git
cd SENTIMENT-ANALYSIS-APP-
```

2. Install the necessary dependencies (we strongly recommend Python 3.7+ for compatibility with all pre-compiled C-extensions):
```bash
python -m pip install -r requirements.txt
```

3. Train the Naïve Bayes model (a pre-configured dummy dataset snippet is included for quick generation):
```bash
python train_model.py
```

4. Launch the local Flask server natively:
```bash
python app.py
```

5. Visit **http://127.0.0.1:5000** in your web browser.

## Cloud Deployment (Vercel)
This project is fully structurally compliant with Vercel Serverless Functions. 
The repository includes a customized `vercel.json` file which automatically converts the Python Flask instance (`app.py`) into an active cloud microservice.

To deploy:
1. Push this repository to your GitHub account.
2. Sign in to your [Vercel Dashboard](https://vercel.com/dashboard).
3. Click "Add New Project" and import your `SENTIMENT-ANALYSIS-APP-` Git repository.
4. Deploy! No further configuration is necessary. Vercel's Python runtime will natively install the `requirements.txt` and launch the API via Serverless Functions.
