# Algorithmic Bias in AI Decision-Making: Implications for Autonomous Systems

## Overview
This project investigates whether a real-world AI decision-making tool exhibits demographic bias, and whether removing a sensitive trait from a model actually guarantees fairness — with implications for the design of future autonomous and robotic systems, which learn from data the same fundamental way.

## Motivation
AI systems are increasingly used to make consequential decisions about people. COMPAS, a risk-assessment tool used in U.S. courts to predict reoffense risk, is a well-documented case study for this kind of system. Robots and autonomous systems belong to the same broad category — programs that learn patterns from historical data and use them to classify, prioritize, or act. A bias mechanism demonstrated in one is a plausible risk in the other. This project does not test a robotic system directly; it demonstrates a mechanism, using COMPAS as the case study, that could extend to any system in the same category.

## Dataset
- **Source:** COMPAS two-year recidivism dataset (public, widely used in AI fairness research)
- **Size:** 7,214 original records, cleaned to 6,172 usable records
- **Cleaning:** Removed records with unreliable COMPAS screening timing (more than 30 days from arrest), invalid recidivism data, non-criminal traffic charges, and missing risk labels — matching standard, established filtering methodology for this dataset
- **Key variables used:** sex, age, prior offense count, juvenile offense counts, charge degree, and the actual two-year recidivism outcome

## Methodology
1. Cleaned and filtered the dataset using standard rules for this dataset
2. Measured how often COMPAS's own risk labels were wrong, broken down by age and sex
3. Built three separate classification models — Decision Tree, Naive Bayes, and linear SVM — to independently predict recidivism
4. Tested each model twice: once with age **excluded** as an input, once with age **included** directly, to test both real-world scenarios (hidden vs. visible demographic data)
5. Evaluated using an 80/20 train-test split and confirmed results with 5-fold cross-validation
6. Compared false positive rates (safe people wrongly flagged as high-risk) and false negative rates (people who reoffended wrongly cleared as safe) across all models and demographic groups

## Repository Structure
```
├── notebooks/
│   └── bias_analysis.ipynb     # full analysis, cleaning through modeling
├── results/
│   ├── age_fpr_chart.png
│   └── sex_fnr_chart.png
├── requirements.txt
└── README.md
```

## How to Run
```bash
git clone https://github.com/BrianaSkinner/algorithmic-bias-compas.git
cd algorithmic-bias-compas
pip install -r requirements.txt
jupyter notebook notebooks/bias_analysis.ipynb
```

## Results

**Model accuracy** (5-fold cross-validated): Decision Tree 65.3% (±1.9), Naive Bayes 61.9% (±0.8), SVM 64.4% (±1.5) — consistent with COMPAS's own known accuracy ceiling for this prediction task.

**Age:** Excluding age from the models produced little demographic disparity in most cases. Including age directly caused a dramatic effect specifically in the Decision Tree — the false-positive rate for under-25 defendants rose from 15.2% to 50.8%, while the over-45 group's rate dropped. Naive Bayes and SVM showed only mild reactions (+2.3 and +3.0 points respectively), indicating this effect is tied to how Decision Trees create sharp threshold splits rather than a universal property of all algorithms.

**Sex:** Across all three models, men were more often wrongly flagged as high-risk when actually safe (higher false positive rate), while women who actually reoffended were more often wrongly cleared as safe (higher false negative rate) — a consistent pattern across every algorithm tested. (Note: only 91 women in the test set actually reoffended, so these figures are read as a consistent direction rather than precise values.)

**Conclusion:** Overall accuracy does not reveal how a model's errors are distributed. Excluding a sensitive trait does not guarantee fair outcomes, and including it directly does not "fix" bias either — it can relocate or amplify it, and the effect depends on which algorithm is used, not only which data is used.

## Limitations
- This analysis measures fairness using one specific, common definition — equal error rates across groups. Other fairness definitions exist in the literature and can be mathematically incompatible with this one; this project does not resolve which definition is "correct."
- Small subgroup sizes (e.g., 91 female reoffenders in the test set) mean some percentages should be read as directional trends, not precise figures.
- This project does not test a robotic or autonomous system directly — it demonstrates a mechanism using a real-world AI decision-making case study, with the extension to robotics remaining a hypothesis for future work.

## Future Work
- Test additional proxy variables not available in this dataset (e.g., geographic/zip code data)
- Apply the same analysis to larger, more diverse datasets
- Extend this bias-auditing approach to real robotic and autonomous decision-making systems, ideally as part of future PhD research

## Acknowledgments
- Santosh Joshi, PhD Candidate — FIU Applied Research Center, for guidance throughout this project
- Robert Diaz, Senior Project Director, Title III HSI STEM Grant
- Project ACCESS, Broward College & FIU Applied Research Center

## Author
Briana Skinner — [brianaskinner.com](https://brianaskinner.com) | [LinkedIn](https://www.linkedin.com/in/briana-skinner)
