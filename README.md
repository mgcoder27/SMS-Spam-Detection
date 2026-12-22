# SMS Spam Classifier

A Streamlit app that classifies a text message as spam or not spam. It preprocesses the message with NLTK, transforms it with the saved TF-IDF vectorizer, and predicts with a trained Multinomial Naive Bayes model.

## Project files

- `app.py` - Streamlit application and message preprocessing.
- `model.pkl` - Trained classifier used for predictions.
- `vectorizer.pkl` - Fitted TF-IDF vectorizer.
- `spam.csv` - Labeled SMS dataset used for training.
- `sms-spam detection.ipynb` - Notebook containing data exploration and model training.

## Setup

Create and activate a virtual environment, then install the dependencies:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Download the NLTK tokenizer and stopword data required by the app:

```powershell
python -c "import nltk; nltk.download('punkt_tab'); nltk.download('stopwords')"
```

The saved model was created with scikit-learn 1.9.0. Keep that version installed when loading the pickle files.

## Run

From the project directory, start the app with:

```powershell
python -m streamlit run app.py
```

Open the local URL printed by Streamlit, enter a message, and select **Predict**.

In VS Code, you can also run **Terminal: Run Task** and choose **Run SMS Spam Classifier**.

## Deploy to Render

The repository includes a Render Blueprint in `render.yaml`. In the Render Dashboard, create a new Blueprint and select this GitHub repository on the `main` branch. Review the service configuration and apply it to build and deploy the app.

The Blueprint installs the dependencies and NLTK data during the build, then starts Streamlit on Render's assigned port. It uses Render's free web service plan.
