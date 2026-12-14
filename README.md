# 🎓 Predicting University Student Outcomes

Will a student **drop out**, **stay enrolled** or **graduate**? A three-class prediction made at the end of the first year (2nd semester).

*Machine Learning & AI course project, topic A4 · Group One · Turin Polytechnic University in Tashkent*

📄 [Report](report.pdf) · 📊 [Presentation](Predicting_University_Student_Outcomes.pdf) · 💻 [Notebook](student_outcomes.ipynb)

## Highlights

| Final model | Features | Test macro-F1 | Test accuracy |
|---|---|---|---|
| Softmax regression (balanced, C=1) | 17 of 36 | **0.694** | **0.732** |

## Model comparison

| Model | CV macro-F1 | Validation macro-F1 |
|---|---|---|
| **Softmax regression** | **0.728** | **0.734** |
| SVM (RBF) | 0.719 | 0.717 |
| Neural network (128-64-32) | 0.717 | 0.715 ± 0.009 |
| k-nearest neighbours | 0.624 | 0.648 |

## What we learned

- **Study results matter most.** Macro-F1 grows from 0.569 at enrolment to 0.667 after semester 1 and 0.704 after semester 2.
- **Money matters too.** 87% of students with unpaid tuition drop out (25% of the others), measured on the training set.
- **Possible leakage.** Without the tuition status, CV macro-F1 falls from 0.728 to 0.697.
- **Deeper is not better.** A 100-layer network predicts a single class (macro-F1 0.162).
- **Enrolled is the hardest class** (test F1 0.50).

## Project structure

```
├── student_outcomes.ipynb                      # full pipeline: EDA, models, experiments
├── data.csv                                    # UCI dataset (separator ";")
├── report.pdf                                  # written report
├── Predicting_University_Student_Outcomes.pdf  # presentation
├── Predicting_University_Student_Outcomes.pptx
├── requirements.txt
└── README.md
```

## How to run

Python 3.12 is recommended.

```bash
git clone https://github.com/bobov1190/MLP.git
cd MLP
python -m venv .venv
.venv\Scripts\activate        # Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook student_outcomes.ipynb
```

Then choose **Run All**. The random seed is 42. Neural network results may differ slightly between machines and library versions.

## Dataset

[Predict Students' Dropout and Academic Success](https://doi.org/10.24432/C5MC89), UCI Machine Learning Repository: 4,424 students, 36 features, licensed under CC BY 4.0.

## Who did what

| Member | Responsibility |
|---|---|
| **Hudoyorov Bahodir** | 🔍 Analysis of the dataset |
| **Qayumjonov Rahmatulloh** | 🤖 Models |
| **Zokirov Bahodir** | 🧪 Experiments |

**AI assistance:** an AI assistant (Claude, Anthropic) was used to draft the report and this README from the notebook results.

> The model is meant to help advisers offer support, not to make decisions about students.
