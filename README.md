# Phishing Website Classification with Machine Learning

Classifying websites as **phishing**, **suspicious** or **legitimate** from nine behavioural and URL features, using a Decision Tree and a Random Forest in scikit-learn.

**Result in one line:** both models reach about **88% accuracy** on a stratified 20% hold-out set; the small *suspicious* class is the hard one (F1 about 0.65 to 0.67).

## Dataset

- **Source:** [UCI Machine Learning Repository, Website Phishing](https://archive.ics.uci.edu/dataset/379/website+phishing) (file: `PhishingData.arff`)
- **Size:** 1,353 websites, 9 predictors and 1 target (`Result`)
- **Classes:** `-1` phishing (702), `0` suspicious (103), `1` legitimate (548)
- **Quality:** no missing values; duplicate rows were kept because they reflect repeated real-world patterns

| Feature | Meaning |
|---|---|
| `SFH` | Server form handler behaviour |
| `popUpWidnow` | Pop-up window use (spelling as in the source file) |
| `SSLfinal_State` | SSL certificate status |
| `Request_URL` | Share of external objects requested by the page |
| `URL_of_Anchor` | Behaviour of anchor links |
| `web_traffic` | Site traffic rank signal |
| `URL_Length` | Length category of the URL |
| `age_of_domain` | Domain age signal |
| `having_IP_Address` | Whether an IP address is used in the URL |

## Method

1. **Load:** parse the `.arff` file with `liac-arff` into a pandas DataFrame
2. **Explore:** class balance, feature distributions, correlation matrix, PCA projection
3. **Split:** 80/20 train/test, `stratify=y`, `random_state=42` (1,082 train / 271 test rows)
4. **Model:** `DecisionTreeClassifier` and `RandomForestClassifier` with default settings
5. **Evaluate:** confusion matrix and classification report on the held-out test set

## Results

Test set of 271 websites.

| Model | Accuracy | Macro F1 | F1 phishing | F1 suspicious | F1 legitimate |
|---|---|---|---|---|---|
| Decision Tree | 0.88 | 0.82 | 0.91 | 0.67 | 0.89 |
| Random Forest | 0.88 | 0.81 | 0.90 | 0.65 | 0.88 |

Decision Tree detail (precision / recall): phishing 0.90 / 0.91, suspicious 0.72 / 0.62, legitimate 0.88 / 0.89.

**Reading the results:** the models separate phishing and legitimate sites well. *Suspicious* has only 103 examples, so recall is lower, and class weighting or resampling would be the next thing to try.

### Visuals

| Class distribution | Feature correlation |
|---|---|
| ![Target class distribution](images/target_distribution.png) | ![Correlation matrix](images/correlation_matrix.jpg) |

## Repository layout

```
Data_Analystic_Project .ipynb              Main notebook (analysis and models)
PhishingData.arff                          Dataset
Data_Analystic_Project_Report.pdf          Written report
Phishing_Project_Detailed_Presentation.pptx   Slide deck
images/                                    Figures used above
```

## Run it

```bash
git clone https://github.com/adibamba/phishing-classification.git
cd phishing-classification
python -m venv .venv && source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install pandas numpy scikit-learn seaborn matplotlib liac-arff jupyter
jupyter notebook "Data_Analystic_Project .ipynb"
```

Run all cells top to bottom. Results are reproducible because the split and models use `random_state=42`.

## Limitations and next steps

- [ ] Add cross-validation and hyperparameter search instead of a single split
- [ ] Handle the small *suspicious* class (class weights, SMOTE) and compare macro F1
- [ ] Add feature importance and a short error analysis
- [ ] Add a `requirements.txt` and a script version of the notebook

## Author

**Abdoulie A. Jallow**: Azure, Microsoft 365 and security engineer (MSc Applied Mathematics and Computer Science) · [aajallow.live](https://aajallow.live) · [LinkedIn](https://www.linkedin.com/in/abdoulie-a-j-339ba4226)
