# Metrics and Formulas

This folder explains the main mathematical metrics used in fairness, bias identification, risk scoring, and support-priority analysis.

The aim is to make the formulas easy to understand for students, teachers, and beginners who want to connect mathematics with real-world decision-making.

---

## Why Metrics Matter

Fairness and bias are often discussed in words, but mathematics helps convert broad questions into measurable signals.

For example:

- Are different groups receiving similar outcomes?
- Is one group performing below the overall average?
- Is a student showing academic risk signals?
- Which students may need support first when resources are limited?

Metrics do not give the final answer, but they help us ask clearer questions.

---

## 1. Pass Indicator

### Formula

```text
Pass_i = 1 if G3_i >= 10
Pass_i = 0 if G3_i < 10
```

### Meaning

This converts a final grade into a simple pass/fail outcome.

In many 0 to 20 grading systems, a grade of 10 or above is treated as passing.

### Why it is useful

It helps compare success rates across different groups.

---

## 2. Group Pass Rate

### Formula

```text
Group Pass Rate = Number of students who passed in the group / Total number of students in the group
```

or

```text
P(Pass | group = g) = Sum(Pass_i for group g) / n_g
```

### Meaning

This tells us what percentage of students passed within a particular group.

### Example

If 40 out of 50 students in a group pass:

```text
Group Pass Rate = 40 / 50 = 0.80 = 80%
```

### Why it is useful

It helps detect whether one group has a much lower success rate than another group.

---

## 3. Overall Pass Rate

### Formula

```text
Overall Pass Rate = Total number of students who passed / Total number of students
```

### Meaning

This gives the average pass rate for the whole dataset.

### Why it is useful

It becomes a baseline for comparing different groups.

---

## 4. Average Grade

### Formula

```text
Average Grade = Sum of student grades / Number of students
```

### Meaning

This gives the average score of a group or the whole dataset.

### Why it is useful

A group may have a similar pass rate but still have a lower average grade. Looking at both pass rate and average grade gives a better view.

---

## 5. Average Grade Gap

### Formula

```text
Average Grade Gap = Group Average Grade - Overall Average Grade
```

### Meaning

This shows whether a group is scoring above or below the overall average.

### Interpretation

```text
Positive gap  = group average is above overall average
Negative gap  = group average is below overall average
Zero gap      = group average is equal to overall average
```

### Why it is useful

It gives a simple measure of performance difference.

---

## 6. Statistical Parity Difference

### Formula

```text
SPD(g) = P(Pass | group = g) - P(Pass overall)
```

### Meaning

Statistical Parity Difference compares a group’s pass rate with the overall pass rate.

### Interpretation

```text
SPD = 0      → group pass rate equals the overall pass rate
SPD < 0      → group pass rate is below the overall pass rate
SPD > 0      → group pass rate is above the overall pass rate
```

### Example

If the overall pass rate is 80% and a group’s pass rate is 70%:

```text
SPD = 0.70 - 0.80 = -0.10
```

This means the group is 10 percentage points below the overall pass rate.

### Why it is useful

It helps identify groups that may need further review or support.

---

## 7. Disparate Impact Ratio

### Formula

```text
DI(g) = P(Pass | group = g) / P(Pass | best-performing group)
```

### Meaning

Disparate Impact Ratio compares a group’s pass rate with the highest group pass rate.

### Interpretation

```text
DI close to 1    → similar outcome rate to the best-performing group
DI below 0.80    → review trigger in many fairness discussions
DI above 1       → possible only if compared with a non-maximum reference group
```

### Example

If one group has a pass rate of 72% and the best-performing group has a pass rate of 90%:

```text
DI = 0.72 / 0.90 = 0.80
```

### Why it is useful

It helps compare outcomes between groups using a ratio instead of only a difference.

### Caution

A DI value below 0.80 should be treated as a review signal, not as proof of unfairness.

---

## 8. Risk Score

### Formula Example

```text
Risk Score = 0.35 × (1 - G3/20)
           + 0.15 × min(absences, 20)/20
           + 0.20 × min(failures, 4)/4
           + 0.15 × (4 - studytime)/3
           + 0.15 × (traveltime - 1)/3
```

### Meaning

The risk score combines multiple academic and access-related signals into one number.

### Components

| Component | Why it matters |
|---|---|
| Low G3 | Shows current academic struggle |
| Absences | May show disengagement, travel issues, or support needs |
| Failures | Indicates past academic difficulty |
| Low study time | May show habit, time, or planning challenges |
| Travel time | Can reduce energy and time for study |

### Why it is useful

It helps identify students who may need academic support earlier.

### Caution

A risk score should never be used to label a student. It should only be used as a support signal.

---

## 9. Support Priority Score

### Formula Example

```text
Support Priority = 0.50 × Risk Score
                 + 0.25 × Fairness Gap
                 + 0.15 × Absence Pressure
                 + 0.10 × Low Support Indicator
```

### Meaning

This score helps decide which students or groups may need support first when resources are limited.

### Why it is useful

Schools have limited resources such as teacher time, mentoring slots, peer tutoring, devices, and counselling support. A support priority score can help allocate these resources more transparently.

### Caution

This should be reviewed by teachers before any action is taken.

---

## 10. Intersectional Fairness Metric

### Formula

```text
Intersectional SPD(a,b) = P(Pass | A = a and B = b) - P(Pass overall)
```

### Meaning

This compares the pass rate of a combined group with the overall pass rate.

For example:

```text
P(Pass | internet = no and paid tuition = no)
```

### Why it is useful

Sometimes a gap becomes visible only when two conditions are studied together.

### Example Question

Do students without internet access and without paid tuition have lower pass rates than the overall student group?

---

## 11. False Positive Rate

### Formula

```text
False Positive Rate = False Positives / Actual Negatives
```

### Meaning

This measures how often a model incorrectly predicts a positive outcome for cases where the actual outcome is negative.

### Why it is useful

In fairness analysis, we may compare false positive rates across groups to see whether a model makes more mistakes for one group than another.

---

## 12. False Negative Rate

### Formula

```text
False Negative Rate = False Negatives / Actual Positives
```

### Meaning

This measures how often a model incorrectly predicts a negative outcome for cases where the actual outcome is positive.

### Why it is useful

In student-support systems, a false negative may mean a student who needs help is missed.

---

## 13. Intervention Uptake Rate

### Formula

```text
Intervention Uptake Rate = Number of students who accepted support / Number of students offered support
```

### Meaning

This measures whether students are actually using the support offered to them.

### Why it is useful

Game theory reminds us that offering support is not enough. Students must also have an incentive to participate.

---

## 14. Before-and-After Improvement

### Formula

```text
Improvement = Outcome after intervention - Outcome before intervention
```

### Examples

```text
Pass-rate improvement = Pass rate after - Pass rate before
Risk-score reduction = Average risk before - Average risk after
Absence reduction = Average absences before - Average absences after
```

### Why it is useful

It helps measure whether a support action actually made a difference.

---

## Summary Table

| Metric | Main Question |
|---|---|
| Pass Indicator | Did the student pass? |
| Group Pass Rate | What percentage passed in a group? |
| Average Grade Gap | Is a group scoring above or below average? |
| Statistical Parity Difference | Is a group below the overall pass rate? |
| Disparate Impact Ratio | How does a group compare with the best-performing group? |
| Risk Score | Which students show support signals? |
| Support Priority Score | Who may need support first? |
| Intersectional SPD | Do combined conditions reveal sharper gaps? |
| False Positive Rate | Is the model wrongly flagging some groups more often? |
| False Negative Rate | Is the model missing students who need support? |
| Intervention Uptake Rate | Are students using the support offered? |
| Before-and-After Improvement | Did the intervention help? |

---

## Responsible Use Note

Metrics are signals, not final judgments.

A low pass rate, high risk score, or negative fairness gap does not prove that a student, teacher, family, or school is at fault. It only suggests that a pattern deserves review.

Fairness analysis should always be combined with:

- context,
- teacher judgement,
- student voice,
- privacy protection,
- and ethical interpretation.
