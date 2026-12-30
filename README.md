# Expectation Decider | PR-1

**Subject:** Mathematics & Advanced Statistics  
**Student:** Prince Mali  
**GRID:** YOUR_GRID

[Watch the project walkthrough](VIDEO_LINK)

## Project objective

The goal of this project is to study the probability of students passing a competitive mathematics exam. The analysis uses study hours, attendance, participation in group discussions and previous test scores.

## Dataset

The dataset contains 200 synthetic student records and five columns. I used generated data for this probability exercise.

| Column | Description |
| --- | --- |
| study_hours | Hours studied per week |
| attendance | Attendance percentage |
| group_discussion | Yes / No |
| previous_test_score | Marks out of 100 |
| final_exam_pass | Pass / Fail |

## Analysis covered

1. Probability basics and terminology
2. Empirical and theoretical probability
3. Random variable, probability distribution, mean and variance
4. Venn diagram for study hours and attendance
5. Contingency table and joint, marginal and conditional probability
6. Dependence between group discussion and passing
7. Bayes' theorem using the separate historical probabilities given in the question

## Main findings

- 145 of 200 students passed (72.50%).
- 58 students studied more than 10 hours and attended more than 80% of lectures.
- 89 of 113 discussion participants passed (78.76%).
- The exact expected number of passes in a sample of three different students is 2.175; variance is approximately 0.592114.
- Using the supplied historical probabilities, Bayes' theorem gives 77.78% for passing given high attendance.
- Study hours showed the largest observed pass-rate gap (22.11 percentage points). These are associations in synthetic data, not proof of causation.

## Repository files

| File | Purpose |
| --- | --- |
| `student_data.csv` | Dataset |
| `Prince_PR1_Simple.ipynb` | Practical analysis with markdown, Python, tables and charts |
| `Theory_Prince_Mali.pdf` | Handwritten theory pages scanned into one PDF |
| [Theory notes](reference/PR1_Notebook_Prince_Mali.pdf) | Typed reference for questions 1–7 |
| `README.md` | Project overview and video link |

## How to run

Keep the CSV and notebook in the same directory. If needed, install pandas and matplotlib:

```bash
pip install pandas matplotlib
```

Open the notebook in Jupyter or Google Colab, ensure the CSV is accessible in the current working directory, then run all cells from top to bottom. The notebook includes the calculated outputs.

