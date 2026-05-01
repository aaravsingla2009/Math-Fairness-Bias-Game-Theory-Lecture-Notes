# Research Paper Review: Fairness, Bias and Game Theory

This folder collects important research papers and learning references related to fairness, bias, incentives, game theory, and decision-making. The purpose is to help students understand how mathematical ideas can be used to study fairer systems.

This is part of **Maths for a Fairer World**, a student-led learning project by Aarav Singla.

---

## Why This Topic Matters

Fairness is not only an emotional or social idea. It can also be studied using mathematics, statistics, economics, and game theory.

Mathematical tools can help us ask questions such as:

- Are outcomes equal across different groups?
- Are two similar people being treated similarly?
- Are incentives encouraging fair or unfair behaviour?
- Can decision systems be designed to reduce bias?
- What trade-offs exist between fairness, accuracy, efficiency, and incentives?

No single formula can prove that a system is completely fair. However, research papers on algorithmic fairness and mechanism design provide useful ways to measure gaps, understand incentives, and design better decisions.

---

## Key Research Papers and References

### 1. Fairness Through Awareness

**Reference:**  
Dwork, C., Hardt, M., Pitassi, T., Reingold, O., & Zemel, R. (2012). *Fairness Through Awareness*. Proceedings of the 3rd Innovations in Theoretical Computer Science Conference.

**Link:**  
https://arxiv.org/abs/1104.3913

**Summary:**  
This paper introduces the idea that fairness can mean treating similar individuals similarly. Instead of only comparing broad groups, the authors suggest using a task-specific similarity measure to decide whether two individuals should receive similar outcomes. This is known as an individual fairness approach.

**Why it is useful for this project:**  
It shows that fairness is not only about group averages. It also depends on whether individuals who are similar in relevant ways are treated consistently.

**Student takeaway:**  
A fair system should not only ask, "Are group outcomes balanced?" It should also ask, "Are similar people being treated similarly?"

---

### 2. Equality of Opportunity in Supervised Learning

**Reference:**  
Hardt, M., Price, E., & Srebro, N. (2016). *Equality of Opportunity in Supervised Learning*. Advances in Neural Information Processing Systems, 29.

**Link:**  
https://proceedings.neurips.cc/paper/2016/hash/9d2682367c3935defcb1f9e247a97c0d-Abstract.html

**Summary:**  
This paper studies fairness in prediction systems. It introduces fairness ideas such as equalized odds and equality of opportunity. These criteria compare prediction performance across groups, especially whether qualified individuals have similar chances of receiving positive outcomes.

**Why it is useful for this project:**  
It connects fairness with measurable quantities such as error rates, true positive rates, and prediction outcomes. This directly links with fairness metrics such as Statistical Parity Difference and Disparate Impact Ratio.

**Student takeaway:**  
A system can appear accurate overall but still be unfair if one group receives more prediction errors or fewer opportunities than another group.

---

### 3. A Clarification of the Nuances in the Fairness Metrics Landscape

**Reference:**  
Castelnovo, A., Crupi, R., Greco, G., Regoli, D., Penco, I. G., & Cosentini, A. C. (2022). *A clarification of the nuances in the fairness metrics landscape*. Scientific Reports, 12, 4209.

**Link:**  
https://www.nature.com/articles/s41598-022-07939-1

**Summary:**  
This paper explains that many fairness metrics exist and that each metric captures a different idea of fairness. It warns that different metrics may lead to different conclusions about the same system.

**Why it is useful for this project:**  
It supports the responsible-use message of this repository: fairness metrics are signals, not final judgments. A student should understand what each metric means and what it does not measure.

**Student takeaway:**  
There is no single perfect fairness metric. Choosing a metric is also a value judgment.

---

### 4. The Statistical Fairness Field Guide

**Reference:**  
Carey, A. N., & Wu, X. (2023). *The statistical fairness field guide: perspectives from social and formal sciences*. AI and Ethics, 3, 1–23.

**Link:**  
https://link.springer.com/article/10.1007/s43681-022-00183-3

**Summary:**  
This review explains statistical fairness from both technical and social-science perspectives. It highlights that fairness is not only a mathematical question but also a social, legal, and ethical question.

**Why it is useful for this project:**  
It helps connect mathematics with real-world interpretation. It is useful for understanding why fairness must be studied carefully and not only through equations.

**Student takeaway:**  
Mathematics can help measure fairness, but social context is needed to understand what the numbers mean.

---

### 5. Fairness and Machine Learning: Limitations and Opportunities

**Reference:**  
Barocas, S., Hardt, M., & Narayanan, A. (2023). *Fairness and Machine Learning: Limitations and Opportunities*. MIT Press.

**Link:**  
https://fairmlbook.org/

**Summary:**  
This book introduces the foundations of fairness in machine learning. It explains why automated decision-making can create unfair outcomes, how fairness criteria are defined, and why there are limitations and trade-offs in technical solutions.

**Why it is useful for this project:**  
It provides a broad foundation for understanding fairness, bias, machine learning, and social impact.

**Student takeaway:**  
Fairness is not only a coding problem. It includes mathematics, policy, ethics, social context, and human judgment.

---

### 6. Robust Mechanism Design and Social Preferences

**Reference:**  
Bierbrauer, F., & Netzer, N. (2017). *Robust mechanism design and social preferences*. Journal of Public Economics, 149, 59–80.

**Link:**  
https://www.sciencedirect.com/science/article/pii/S0047272717300373

**Summary:**  
This paper studies how mechanism design changes when people do not act only out of self-interest. People may also care about fairness, reciprocity, altruism, or ethical norms. The authors examine how mechanisms can be designed to remain effective under different kinds of social preferences.

**Why it is useful for this project:**  
It connects fairness with game theory and incentives. It shows that real-world decisions depend not only on rules, but also on how people respond to those rules.

**Student takeaway:**  
A fair system must consider incentives and human behaviour, not only mathematical formulas.

---

### 7. Voluntary Redistribution Mechanism in Asymmetric Coordination Games

**Reference:**  
Aoyagi, M., Nishimura, N., & Okano, Y. (2022). *Voluntary redistribution mechanism in asymmetric coordination games*. Experimental Economics, 25, 444–482.

**Link:**  
https://link.springer.com/article/10.1007/s10683-021-09719-6

**Summary:**  
This paper studies coordination games where one player may receive higher benefits than another. It examines whether voluntary redistribution can improve fairness and cooperation.

**Why it is useful for this project:**  
It gives a game-theory example of inequality, coordination, and redistribution. This can help students understand how incentives can affect cooperation.

**Student takeaway:**  
Fairness and cooperation are linked. People may cooperate differently when payoffs are unequal.

---

### 8. First-Choice Maximality Meets Ex-Ante and Ex-Post Fairness

**Reference:**  
Guo, X., Sikdar, S., Xia, L., Cao, Y., & Wang, H. (2023). *First-Choice Maximality Meets Ex-Ante and Ex-Post Fairness*. Proceedings of IJCAI 2023.

**Link:**  
https://www.ijcai.org/proceedings/2023/303

**Summary:**  
This paper studies fair allocation of indivisible items when people have preferences. It explores how to design mechanisms that balance efficiency with fairness guarantees before and after allocation.

**Why it is useful for this project:**  
It connects game theory, allocation, fairness, and mechanism design. It shows that fairness can be studied in practical situations like assigning resources.

**Student takeaway:**  
Fairness can mean different things before and after a decision is made. A system may need to balance efficiency, choice, and fairness.

---

## Possible Student Research Question

Aarav can develop a student paper around this question:

**How can simple mathematical fairness metrics and game-theory ideas help students understand bias, cooperation, and better decision-making?**

This question is suitable because it connects:

- Fairness metrics
- Bias measurement
- Game theory
- Incentives
- Social impact
- Student-friendly mathematical explanation

---

## Possible Paper Structure

### Title

**Mathematics for a Fairer World: A Student Review of Fairness Metrics, Bias and Game Theory**

### Abstract

This paper explores how mathematical tools can help students understand fairness, bias and decision-making. It reviews ideas from algorithmic fairness, including statistical parity, disparate impact, individual fairness and equality of opportunity. It also introduces game-theory concepts such as incentives, coordination games, mechanism design and Nash equilibrium. The paper argues that fairness cannot be captured by a single number, but mathematical reasoning can help identify gaps, ask better questions and design more responsible systems.

### Sections

1. Introduction: Why fairness needs mathematical thinking
2. Fairness metrics: Measuring gaps and outcomes
3. Bias analysis: Hidden barriers and unequal patterns
4. Game theory: Incentives, cooperation and decision-making
5. Limits of mathematical fairness
6. Conclusion: Responsible use of numbers

---

## Responsible Use Note

This folder is for educational purposes. Fairness metrics should not be used as final proof of fairness or unfairness. They should be treated as signals that help people investigate outcomes more carefully.

Fairness requires both mathematical reasoning and human judgment.
