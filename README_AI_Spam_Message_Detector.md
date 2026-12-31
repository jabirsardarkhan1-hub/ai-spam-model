# AI Spam Message Detector

An educational machine-learning project that classifies SMS/text messages as **spam** or **ham (not spam)**. It uses Python, TF-IDF text vectorization, and a Multinomial Naive Bayes classifier. The notebook also includes a Gradio interface and supporting features such as user accounts, detection history, and CSV batch analysis.

## Project objectives

- Identify whether a message is spam or ham.
- Provide a simple interface for testing messages.
- Support batch testing from a CSV file.
- Store user accounts and detection history locally using SQLite.
- Evaluate the model with standard classification metrics.

## Main features

- **Single-message detection:** enter a message and receive a spam/ham prediction.
- **Batch detection:** upload a CSV file containing a `message` column.
- **Model evaluation:** accuracy, precision, recall, F1-score, classification report, and confusion matrix.
- **User accounts:** sign up, log in, and log out.
- **Detection history:** view and manage previous predictions.
- **Model persistence:** save and load the trained model with Joblib.
- **Gradio interface:** use the project through a browser-based interface.

> Feature availability depends on the notebook version you run. Only claim a feature is implemented if it is present and working in your submitted notebook.

## Dataset

This project uses the **UCI SMS Spam Collection Dataset**.

- Dataset page: https://archive.ics.uci.edu/dataset/228/sms+spam+collection
- Total messages: 5,574
- Labels: `ham` and `spam`

## Technology stack

| Tool / library | Purpose |
| --- | --- |
| Python | Main programming language |
| Pandas and NumPy | Data loading and manipulation |
| Scikit-learn | TF-IDF, model training, splitting, and evaluation |
| Multinomial Naive Bayes | Spam/ham classification |
| Matplotlib and Seaborn | Data visualization |
| Gradio | User interface |
| SQLite | Local user and detection-history storage |
| Joblib | Saving and loading the trained model |
| Google Colab / Jupyter | Notebook development |

## How the model works

1. Load the SMS dataset.
2. Clean and prepare the message text.
3. Split the data into training and testing sets.
4. Apply **TF-IDF (Term Frequency–Inverse Document Frequency)** to convert text into numerical features.
5. Train a **Multinomial Naive Bayes** classifier.
6. Evaluate the model on the test data.
7. Predict whether new messages are spam or ham.

## Run in Google Colab

1. Open https://colab.research.google.com/
2. Upload `AI_Spam_Message_Detector.ipynb`.
3. Connect to a runtime.
4. Run the notebook cells from top to bottom.
5. Wait for dataset loading, preprocessing, training, and evaluation to finish.
6. Launch the Gradio interface using the notebook's UI cell.
7. Enter a message or upload a CSV file to test messages.

For a local Jupyter environment, install the libraries used by the notebook:

```bash
pip install gradio scikit-learn pandas numpy matplotlib seaborn nltk joblib
```

Then open the notebook in Jupyter and run its cells in order.

## CSV batch input

For batch detection, upload a CSV file containing a column named `message`.

Example:

```csv
message
"Congratulations! You have won a prize. Claim now."
"Are we still meeting at 5 pm?"
```

## Model evaluation

The notebook evaluates the classifier using accuracy, precision, recall, F1-score, a classification report, and a confusion matrix.

Enter the actual results from your notebook run. Do not use estimated values.

| Metric | Result |
| --- | --- |
| Accuracy | Add measured result |
| Precision | Add measured result |
| Recall | Add measured result |
| F1-score | Add measured result |

## Suggested repository structure

```text
AI-Spam-Message-Detector/
├── AI_Spam_Message_Detector.ipynb
├── README.md
├── .gitignore
└── sample_messages.csv
```

The trained model and local SQLite database may be generated when the notebook runs. They are excluded by `.gitignore` because they are generated or may contain user-specific data.

## Limitations and security notes

- A prediction is not a guarantee. Genuine messages may be flagged as spam, and spam messages may be missed.
- Performance may vary on newer message styles, languages, and topics.
- URL or keyword warnings, if enabled, are heuristic indicators and do not prove that a link is malicious.
- The project analyzes messages entered or uploaded by the user. It does not automatically read or intercept SMS messages on a phone.
- Google Colab runtimes are temporary. Securely save any data you need to keep.
- Do not use real passwords or sensitive personal messages for a public classroom demo.
- If Gradio is launched with `share=True`, its temporary public link may be accessible to anyone who has the link while active. Avoid entering private information.
- The account system is an educational prototype, not production-grade authentication.

## Team contributions

Update this table with your team's names and actual responsibilities.

| Team member | Responsibilities |
| --- | --- |
| Member 1 | User account management |
| Member 2 | Dashboard and interface |
| Member 3 | Spam detection and model integration |
| Member 4 | Detection history and reports |
| Member 5 | Advanced spam analysis |

## Future improvements

- Use larger and more diverse datasets.
- Add support for multiple languages.
- Improve suspicious-link and deceptive-wording detection.
- Add stronger authentication and secure persistent storage.
- Develop a mobile-friendly application.

## License

Add the license selected by your team before distributing or reusing this project. Without a license, do not assume others have permission to reuse the repository.
