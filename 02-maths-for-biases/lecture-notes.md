# Lecture Notes 2: Maths for Biases

**Contributors:** Aarav Singla and Advik Gupta

## 1. What is bias?

Bias means a systematic difference that may create unfair results.

Bias does not always mean someone is intentionally unfair. Sometimes bias appears because of history, access, data, habits, or hidden barriers.

In mathematics, bias can be studied by comparing groups and checking whether some groups consistently receive worse outcomes.

## 2. Why bias is hard to see

Bias can be hidden because people usually look only at the final result.

For example, if a student performs poorly, we may only see the mark. We may not immediately see:

```text
lack of internet access
low study time
high absence
long travel time
no extra support
family pressure
low confidence
```

Math helps us look beyond the final outcome.

## 3. Bias as a measurable gap

A common way to detect bias is to compare outcome rates.

```text
Outcome Gap = Outcome Rate of Group A - Outcome Rate of Group B
```

Example:

```text
Group A pass rate = 82%
Group B pass rate = 68%

Gap = 82% - 68% = 14%
```

A 14 percentage-point gap may be important. It does not prove the reason, but it shows that more review is needed.

## 4. Bias identification steps

A simple bias-checking process is:

```text
Step 1: Define the outcome.
Step 2: Divide data into groups.
Step 3: Calculate outcome rate for each group.
Step 4: Compare each group with the overall rate.
Step 5: Flag large gaps for review.
Step 6: Think of supportive actions.
```

This process makes bias analysis systematic.

## 5. Group pass rate

Group pass rate is one of the easiest bias metrics.

```text
Group Pass Rate = Passing members of the group / Total members of the group
```

Example:

```text
Group B has 40 people.
28 people pass.

Group Pass Rate = 28 / 40 = 70%
```

Now compare this with the overall pass rate.

## 6. Average gap

An average gap compares the average score of a group with the overall average.

```text
Average Gap = Group Average - Overall Average
```

Example:

```text
Overall average = 12
Group average = 10.5

Average Gap = 10.5 - 12 = -1.5
```

The group is 1.5 points below the overall average.

## 7. Statistical Parity Difference for bias

SPD helps measure whether one group is below the overall outcome rate.

```text
SPD(group) = P(success | group) - P(success overall)
```

Example:

```text
P(success overall) = 0.78
P(success | group) = 0.68

SPD = 0.68 - 0.78 = -0.10
```

This means the group is 10 percentage points below the overall rate.

## 8. Disparate Impact Ratio for bias

DI helps compare a group with a reference group.

```text
DI = P(success | group) / P(success | reference group)
```

Example:

```text
P(success | group) = 0.64
P(success | reference group) = 0.80

DI = 0.64 / 0.80 = 0.80
```

A low DI value is a review signal.

## 9. Review flags

A review flag means:

```text
Look deeper.
Ask why this pattern exists.
Think about what support may reduce the gap.
```

A review flag does not mean:

```text
This group is bad.
This student is weak.
This proves discrimination.
```

Bias mathematics must be used carefully and respectfully.

## 10. Examples of possible bias signals

Common bias signals can include:

```text
lower pass rate
lower average score
higher absence
lower access to support
higher risk score
lower participation
```

Each signal should lead to a question.

Example:

```text
Signal: A group has lower pass rate.
Question: Is this because of access, support, time, confidence, or another factor?
```

## 11. Intersectional bias

Intersectional bias means checking two or more factors together.

A person may belong to more than one group. Sometimes the combined group faces a stronger gap.

Example combinations:

```text
Gender × Internet Access
Family Size × Study Time
Travel Time × Attendance
Support Access × Outcome
```

Formula:

```text
Intersectional Gap = Outcome Rate of combined group - Overall Outcome Rate
```

Example:

```text
Overall pass rate = 78%
Pass rate for Group X with low access = 62%

Intersectional Gap = 62% - 78% = -16%
```

This may show a hidden opportunity gap.

## 12. Correlation is not causation

This is one of the most important lessons.

If two things happen together, it does not mean one caused the other.

Example:

```text
Students receiving support may have lower marks.
```

This does not mean support caused lower marks. It may mean struggling students were given support after they started facing difficulty.

Correct thinking:

```text
Pattern found → investigate reason → design support → measure improvement
```

## 13. Responsible language

Use safe and respectful words:

```text
review signal
support gap
opportunity gap
needs deeper analysis
may require support
```

Avoid harmful words:

```text
bad group
weak student
biased student
proof of discrimination
```

## 14. Key takeaway

Maths for biases means using group comparisons, averages, ratios, and gaps to find patterns that deserve review. The goal is to understand and reduce unfair barriers.
