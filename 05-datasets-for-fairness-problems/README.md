# Datasets for Fairness, Bias and Decision-Making Problems

This folder lists well-known public datasets that can be used to study fairness, bias, incentives, and decision-making using mathematics and simple data analysis.

These datasets are useful for students who want to move from lecture notes to practical examples.

---

## Purpose of This Folder

Fairness and bias can be studied more clearly when we look at real or realistic datasets. A dataset can help us ask questions such as:

- Are outcomes different across groups?
- Are some groups receiving lower approval or success rates?
- Is a model making more errors for one group than another?
- Which fairness metric should be used?
- What are the limitations of using only numbers?

This folder does not claim that any dataset can prove fairness or unfairness by itself. Datasets should be used carefully, with context and human judgement.

---

## 1. Adult Census Income Dataset

**Source:** UCI Machine Learning Repository  
**Link:** https://archive.ics.uci.edu/dataset/2/adult

**What it contains:**  
Demographic and employment-related information used to predict whether a person earns more than a certain income threshold.

**Possible fairness question:**  
Do prediction outcomes differ across gender, race, education, or occupation groups?

**Useful for studying:**

- Statistical Parity Difference
- Disparate Impact Ratio
- Group outcome rates
- Bias in income prediction
- Limits of using demographic data

**Student note:**  
This is one of the most commonly used datasets in algorithmic fairness examples.

---

## 2. COMPAS Recidivism Dataset

**Source:** ProPublica  
**Link:** https://github.com/propublica/compas-analysis

**What it contains:**  
Data related to criminal justice risk scores and recidivism outcomes.

**Possible fairness question:**  
Do risk scores or prediction errors differ across racial groups?

**Useful for studying:**

- False positive rates
- False negative rates
- Equalized odds
- Equality of opportunity
- Fairness trade-offs
- Ethical limits of prediction systems

**Student note:**  
This dataset is important but sensitive. It should be used only for educational and ethical discussion, not for making real-world judgments about individuals.

---

## 3. German Credit Dataset

**Source:** UCI Machine Learning Repository  
**Link:** https://archive.ics.uci.edu/dataset/144/statlog+german+credit+data

**What it contains:**  
Financial and personal information used to classify credit risk.

**Possible fairness question:**  
Are credit decisions or risk predictions different across age, gender, employment, or housing groups?

**Useful for studying:**

- Credit fairness
- Risk scoring
- Disparate impact
- Decision thresholds
- Responsible lending examples

**Student note:**  
This dataset is useful for connecting fairness with economics and finance.

---

## 4. Bank Marketing Dataset

**Source:** UCI Machine Learning Repository  
**Link:** https://archive.ics.uci.edu/dataset/222/bank+marketing

**What it contains:**  
Information from bank marketing campaigns, including whether a customer subscribed to a term deposit.

**Possible fairness question:**  
Do marketing outcomes differ across age, job type, marital status, education, or contact method?

**Useful for studying:**

- Outcome rates
- Group comparison
- Marketing bias
- Decision-making in finance
- Customer targeting fairness

**Student note:**  
This dataset is easier to understand than many legal or medical datasets, making it suitable for beginner projects.

---

## 5. Student Performance Dataset

**Source:** UCI Machine Learning Repository  
**Link:** https://archive.ics.uci.edu/dataset/320/student+performance

**What it contains:**  
Student academic performance data, including school, study time, family background, grades, and other attributes.

**Possible fairness question:**  
Are academic outcomes associated with access, family background, study time, or school-related factors?

**Useful for studying:**

- Education fairness
- Outcome gaps
- Academic support analysis
- Bias in student success prediction
- Responsible use of educational data

**Student note:**  
This dataset fits well with student-led research because it connects fairness with education and learning.

---

## 6. Communities and Crime Dataset

**Source:** UCI Machine Learning Repository  
**Link:** https://archive.ics.uci.edu/dataset/183/communities+and+crime

**What it contains:**  
Community-level social, economic, and crime-related variables.

**Possible fairness question:**  
How can social and economic factors influence outcomes across communities?

**Useful for studying:**

- Community-level inequality
- Social indicators
- Correlation versus causation
- Ethical interpretation of sensitive data

**Student note:**  
This dataset should be handled carefully because community-level data can easily be misinterpreted.

---

## 7. Law School Admission Dataset

**Source:** Commonly used in fairness research  
**Example Link:** https://github.com/tailequy/fairness_dataset/tree/main/experiments/data/law_school

**What it contains:**  
Law school admission and performance-related data often used in fairness studies.

**Possible fairness question:**  
Are predicted outcomes different across demographic groups?

**Useful for studying:**

- Education and admission fairness
- Group comparison
- Prediction fairness
- Responsible interpretation of academic data

**Student note:**  
This dataset is useful for discussing fairness in admissions and academic opportunities.

---

## 8. ACS Public Use Microdata / Folktables

**Source:** American Community Survey through Folktables  
**Link:** https://github.com/socialfoundations/folktables

**What it contains:**  
Large-scale census-style data used to create benchmark prediction tasks related to income, employment, mobility, and public coverage.

**Possible fairness question:**  
Do prediction outcomes differ across demographic groups in large-scale social datasets?

**Useful for studying:**

- Fairness benchmarking
- Income prediction
- Employment prediction
- Large-scale social data analysis
- Group fairness metrics

**Student note:**  
This is more advanced than the UCI datasets and may be better for later-stage analysis.

---

## 9. HMDA Mortgage Dataset

**Source:** Consumer Financial Protection Bureau  
**Link:** https://ffiec.cfpb.gov/data-publication/

**What it contains:**  
Mortgage application and lending data in the United States.

**Possible fairness question:**  
Are loan approval outcomes different across groups or locations?

**Useful for studying:**

- Lending fairness
- Approval rate gaps
- Disparate impact
- Financial decision-making
- Policy and regulation discussion

**Student note:**  
This dataset is very relevant for finance and fairness, but it may require more careful data preparation.

---

## Beginner-Friendly Dataset Choices

For a student starting this topic, the easiest datasets are:

1. **Student Performance Dataset** — best for education fairness
2. **Bank Marketing Dataset** — best for finance and decision-making
3. **Adult Census Income Dataset** — best for classic fairness metrics
4. **German Credit Dataset** — best for credit and risk examples

---

## Possible Mini Project Ideas

### Mini Project 1: Outcome Rate Comparison

Use the Student Performance Dataset or Bank Marketing Dataset.

**Question:**  
Do different groups have different success rates?

**Metrics:**

- Group outcome rate
- Average gap
- Statistical Parity Difference

---

### Mini Project 2: Disparate Impact Example

Use the Adult Census Income Dataset or German Credit Dataset.

**Question:**  
Does one group receive a positive outcome at a much lower rate than another group?

**Metrics:**

- Disparate Impact Ratio
- Group comparison table
- Outcome gap

---

### Mini Project 3: Prediction Error Fairness

Use the COMPAS Dataset or Adult Census Income Dataset.

**Question:**  
Does a prediction model make more errors for one group than another?

**Metrics:**

- False positive rate
- False negative rate
- Accuracy by group
- Equality of opportunity discussion

---

## Responsible Use Note

Datasets can reveal patterns, but they do not automatically explain why those patterns exist. Many datasets contain historical, social, or structural inequalities. A mathematical result should be treated as a signal for deeper investigation, not as final proof.

When using fairness datasets, students should always ask:

- What does each variable really mean?
- Is the dataset complete?
- Could the data reflect historical inequality?
- Are sensitive attributes being handled responsibly?
- What context is needed before making conclusions?

Fairness requires both mathematical analysis and ethical judgement.
