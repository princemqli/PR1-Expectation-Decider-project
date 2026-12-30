# Expectation Decider

**Prince Mali** · Mathematics & Advanced Statistics · PR-1

[Watch my project explanation](PASTE_VIDEO_LINK_HERE)

I started with a simple question. How often did students pass the maths exam if they studied more than 10 hours a week?

Out of 102 students who studied more than 10 hours, 85 passed. That works out to **83.33%**. Among the 98 students who studied 10 hours or less, 60 passed, or **61.22%**. I wanted to see how that difference compared with attendance, group discussions and previous marks.

## The data

I used 200 synthetic student records for this exercise. Each row contains weekly study hours, attendance as a percentage, participation in group discussions, previous marks out of 100 and the final exam result. I checked all five columns in Pandas and found no missing values.

## 1. Picking one student at random

Each of the 200 records has an equal chance of being picked. Together, they form the sample space. An event is a set of records that meets a condition. I calculated its probability by dividing the number of matching records by 200.

| Event | Students | Probability |
|---|---:|---:|
| Passed the exam | 145 | 72.50% |
| Studied more than 10 hours a week | 102 | 51.00% |
| Attended more than 80% of classes | 84 | 42.00% |
| Took part in group discussions | 113 | 56.50% |

Passing and failing are complementary events here. The remaining 55 students failed, so the probability of picking someone who failed was 55/200, or 27.50%.

## 2. Two ways to calculate probability

I needed the exam results to find the **empirical probability** of passing. I counted 145 passes in 200 records, which gave me 72.50%.

For **theoretical probability**, I numbered the records from 1 to 200 and asked how likely I was to pick an even row number. Exactly 100 numbers are even, so the answer is 100/200 = 50%. I could work that out before looking at a single exam result.

## 3. What if I pick three students?

I used X for the number of passes in a group of three. Since I’m choosing three different students, I can’t pick the same person twice. I used the hypergeometric distribution to account for that.

There are 1,313,400 possible groups. For exactly two passes, I can choose two students from the 145 who passed and one from the 55 who failed. That gives 10,440 × 55 = 574,200 groups.

| Passes in the group | Possible groups | Probability |
|---:|---:|---:|
| 0 | 26,235 | 0.019975 |
| 1 | 215,325 | 0.163945 |
| 2 | 574,200 | 0.437186 |
| 3 | 497,640 | 0.378894 |
| **Total** | **1,313,400** | **1.000000** |

**Two passes** was the most likely result at 43.72%. I multiplied each possible value of X by its probability and added the results to get a mean of **2.175**. For the variance, I used E(X²) − E(X)² ≈ 5.322739 − 2.175² = **0.592114**.

## 4. Where study time and attendance overlap

I drew a Venn diagram in the notebook. One circle represents students who studied more than 10 hours a week. The other represents students with attendance above 80%.

| Region | Students |
|---|---:|
| Study time only | 44 |
| Both conditions | 58 |
| Attendance only | 26 |
| Neither condition | 72 |

Adding 102 and 84 counts the 58 students in the middle twice. Subtracting them once gives 128 students who met at least one condition. That’s **64%** of the class, while **29%** met both conditions.

## 5. Group discussions and exam results

I used a contingency table to see who passed in each group.

| Joined a discussion | Pass | Fail | Total |
|---|---:|---:|---:|
| Yes | 89 | 24 | 113 |
| No | 56 | 31 | 87 |
| **Total** | **145** | **55** | **200** |

Three questions came out of this table.

- **Joint probability.** How many students both participated and passed? 89 out of 200, or **44.50%**.
- **Marginal probability.** How many passed overall? 145 out of 200, or **72.50%**.
- **Conditional probability.** Among the students who participated, how many passed? 89 out of 113, or **78.76%**.

## 6. Why the same 89 students give two different answers

The first time, I was choosing from all 200 students. Once I knew the student had joined a discussion, I only needed the Yes row. That changed the denominator from 200 to 113.

The pass rate among participants was 78.76%, compared with 72.50% overall. Since those probabilities differ, participation and passing are **dependent in this sample**. They can happen together, as those 89 students show, so they aren’t mutually exclusive.

## 7. Checking the attendance question with Bayes’ theorem

The last question gives a separate set of historical figures. High attendance was recorded for 70% of students who passed, 40% of students who failed and 60% of students overall.

I first found the overall probability of passing, p.

```text
0.60 = 0.70p + 0.40(1 − p)
0.60 = 0.30p + 0.40
   p = 0.20 / 0.30 = 2/3

P(Pass | High attendance) = (0.70 × 2/3) / 0.60
                          = 7/9 ≈ 77.78%
```

I checked the answer with a group of 30 students. Under these assumptions, 20 would pass and 10 would fail. Of those, 14 who passed and 4 who failed would have high attendance. That gives 14 passes among 18 students, or **77.78%**.

The CSV gives **78.57%** because 66 of its 84 students with high attendance passed. The two calculations use different data.

## What stood out

I compared the pass rates within each group. For previous marks, I chose 60 out of 100 as the cutoff.

| Condition | Pass rate if met | Pass rate otherwise | Gap in percentage points |
|---|---:|---:|---:|
| Studied more than 10 hours a week | 83.33% | 61.22% | 22.11 |
| Scored at least 60 on the previous test | 80.00% | 60.00% | 20.00 |
| Joined a group discussion | 78.76% | 64.37% | 14.39 |
| Attended more than 80% of classes | 78.57% | 68.10% | 10.47 |

Study time showed the largest gap, with previous marks close behind. But 60 students who studied 10 hours or less still passed, and 17 who studied more than 10 hours failed. I wouldn’t use that cutoff alone to predict an individual result.

The Venn diagram also shows why it’s difficult to separate the effects of study time and attendance. Some students belong to both groups. These figures describe patterns in the generated sample and can’t establish what caused a particular student to pass.

## How to run the project

I used Python, Pandas and Matplotlib. Keep `Prince_PR1_Simple.ipynb` and `student_data.csv` in the same folder. Open the notebook in Jupyter or VS Code and run the cells in order. The saved outputs include the probability chart, Venn diagram and pass-rate comparison.
