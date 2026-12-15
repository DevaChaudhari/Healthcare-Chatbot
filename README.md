# Healthcare Chatbot

A desktop chatbot that asks about your symptoms one at a time, predicts the most likely condition and suggests a doctor to consult. Under the hood it is a decision tree classifier trained on symptom data, with the tree's own questions turned into a conversation.

> This is a learning project, not a medical tool. Its predictions are not medical advice.

## How it works

![Healthcare Chatbot architecture](docs/architecture.png)

1. **Train:** a scikit-learn `DecisionTreeClassifier` learns from 4,920 records covering 132 symptoms and 41 conditions.
2. **Ask:** the chatbot walks the trained tree from the root. Each node is a symptom, asked as a yes or no question, and each answer picks the next branch.
3. **Predict:** the leaf it reaches is the predicted condition. The bot lists the symptoms you confirmed next to the symptoms usually seen with that condition and reports a confidence level based on the overlap.
4. **Recommend:** it looks up a matching doctor for that condition and shows a link to their profile.

## Features

- Tkinter desktop interface with registration and login screens
- Guided yes or no symptom questions instead of free text
- Predicted condition with a confidence level
- Doctor recommendation with a clickable link
- A console version of the same chatbot

## Project structure

| File | Purpose |
| --- | --- |
| `QuestionDiagonosisTkinter.py` | Main application: login, registration and the chatbot GUI |
| `healthcare_chatbotConsole.py` | Console version of the chatbot |
| `newlogin.py` | Standalone login and registration screens |
| `Training.csv`, `Testing.csv` | Symptom records used to train and test the classifier |
| `doctors_dataset.csv` | Doctor names and profile links, one per condition |

## Running it

```bash
pip install numpy pandas scikit-learn matplotlib
python QuestionDiagonosisTkinter.py      # desktop app
python healthcare_chatbotConsole.py      # console version
```

Tkinter ships with the standard Python installer on Windows and macOS.

## Limitations

- The login is a demonstration only: accounts are saved as plain text files on the local machine.
- A single decision tree asks a fixed sequence of questions and cannot weigh symptoms it never asks about.

## Tech stack

Python, scikit-learn, pandas, NumPy, Tkinter

## Author

**Devendra Chaudhari** · [Portfolio](https://devachaudhari.github.io/Devendra-Portfolio/) · [LinkedIn](https://www.linkedin.com/in/devendra-chaudhari-40a79321a/)
