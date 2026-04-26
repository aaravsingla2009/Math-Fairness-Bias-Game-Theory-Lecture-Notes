# Lecture Notes 1: Math for Fairness

**Contributors:** Aarav Singla and Advik Gupta

## 1. What is fairness?

Fairness means making decisions in a way that is reasonable, transparent, and not unfairly harmful to any group.

In real life, fairness is not always easy to see. Sometimes two people receive the same treatment, but they do not have the same starting point. Sometimes two groups have different outcomes, but the reason is hidden.

Mathematics helps us study fairness because it can measure differences clearly.

## 2. Why do we need math for fairness?

Without math, fairness can become only an opinion.

For example, someone may say:

```text
Group A and Group B are treated equally.
```

But mathematics can ask:

```text
Do Group A and Group B have similar outcomes?
Do both groups receive similar support?
Are the differences small or large?
Are the differences repeated again and again?
```

Math helps convert a vague idea into measurable questions.

## 3. Basic fairness idea

A simple fairness question is:

```text
Are different groups getting similar positive outcomes?
```

For example, if we define a positive outcome as success, support, selection, or passing, then we can calculate the rate for each group.

```text
Outcome Rate = Number of people with positive outcome / Total number of people
```

Example:

```text
Group A outcome rate = 80 / 100 = 80%
Group B outcome rate = 60 / 100 = 60%
```

The difference is:

```text
Gap = 80% - 60% = 20%
```

This gap does not automatically prove unfairness, but it tells us that we should investigate.

## 4. Average as a fairness tool

The average helps us summarize a group.

```text
Average = Sum of all values / Number of values
```

Example:

```text
Scores = 10, 12, 14, 16
Average = (10 + 12 + 14 + 16) / 4 = 13
```

Averages are useful, but they can hide individual differences.

For fairness, we often compare:

```text
Average of Group A
Average of Group B
Overall Average
```

## 5. Pass rate or success rate

A pass rate is a simple and powerful fairness measure.

```text
Pass Rate = Number of passing students / Total students
```

If one group has a lower pass rate, it may indicate that the group needs more attention or support.

## 6. Statistical Parity Difference

Statistical Parity Difference, or SPD, compares a group outcome rate with the overall outcome rate.

```text
SPD(group) = Outcome Rate of Group - Overall Outcome Rate
```

Meaning:

```text
SPD = 0       → same as overall rate
SPD < 0       → group is below overall rate
SPD > 0       → group is above overall rate
```

Example:

```text
Overall pass rate = 75%
Group pass rate = 65%
SPD = 65% - 75% = -10%
```

This means the group is 10 percentage points below the overall pass rate.

## 7. Disparate Impact Ratio

Disparate Impact Ratio, or DI, compares one group’s outcome rate with the best or reference group’s outcome rate.

```text
DI = Group Outcome Rate / Reference Group Outcome Rate
```

Example:

```text
Group outcome rate = 60%
Reference outcome rate = 80%
DI = 60 / 80 = 0.75
```

A lower DI means the group outcome is much lower than the reference group. It should be treated as a signal to review the situation.

## 8. Risk score

A risk score combines several signals into one number.

A simple risk score may include:

```text
Risk = weight1 × low score signal
     + weight2 × absence signal
     + weight3 × previous difficulty signal
     + weight4 × low support signal
```

The purpose is not to label anyone. The purpose is to identify who may need help earlier.

## 9. Weighted formula

A weighted formula gives different importance to different factors.

Example:

```text
Support Priority = 0.50 × Risk Score
                 + 0.25 × Fairness Gap
                 + 0.15 × Absence Pressure
                 + 0.10 × Low Support Indicator
```

This means:

```text
Risk Score is most important.
Fairness Gap is also important.
Absence Pressure matters.
Low Support Indicator also contributes.
```

Weights make the formula transparent. Anyone can see how the final score was created.

## 10. Why transparency matters

A fair mathematical system should be explainable.

A good fairness formula should answer:

```text
What data was used?
What was measured?
What formula was applied?
What does the number mean?
What action should follow?
```

If people cannot understand the formula, they may not trust it.

## 11. Important caution

A fairness metric is not the final truth. It is a signal.

Correct interpretation:

```text
This group has a lower outcome rate, so we should investigate why.
```

Wrong interpretation:

```text
This group is the problem.
```

Fairness mathematics should be used to support people, not to judge them.

## 12. Key takeaway

Math for fairness means using numbers to compare outcomes honestly, identify gaps, and make decisions more transparent.
