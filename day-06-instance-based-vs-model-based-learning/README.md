# Day 06: Instance-Based vs Model-Based Learning

## 1. Where this fits

For the last few days the topic has been types of machine learning, each time on a different basis:

1. Based on the amount of **supervision** during training (supervised, unsupervised, etc.)
2. Based on how the model **updates in production** (batch vs online learning)
3. Today: based on **how the model learns**

---

## 2. The basic idea: memorising vs understanding

Machines learn in two ways, just like humans.

- **First way: memorising.** The simplest way of learning, basically just remembering things.
- **Second way: understanding the underlying principle.**

Think back to school or college. There were two kinds of people. Some memorised things to get through the exam. Others found something interesting and tried to understand the logic behind it.

ML algorithms are the same:

| Type | What it does | Name |
|---|---|---|
| Holds on to the data and stores it | Memorises | **Instance-based learning** |
| Tries to find the underlying principle or pattern in the data | Understands | **Model-based learning** |

**Why this matters:** in the future, when you study an algorithm, you should be able to identify whether it does model-based or instance-based learning. That's all this video is for.

---

## 3. The example used for both

A dataset of students with three columns:

- IQ
- CGPA
- Placement (yes or no)

This is a **classification** problem. If a new student comes in and we know their IQ and CGPA, we have to predict whether they'll get placed.

Plot it on a graph with IQ on one axis and CGPA on the other. Each point is a student, marked as placed or not placed. Students with high IQ and CGPA are mostly placed, and the others mostly not, but there are a few outliers (someone with good numbers who didn't get placed, someone with weak numbers who did).

---

## 4. Instance-based learning

### How it works

During training, the algorithm **just stores the training data.** It doesn't build any model. It says: "when a question comes, I'll answer it instantly."

Now a new student comes in with some IQ and CGPA. Is the student placed or not?

1. Find the **similarity** between the new point and every other point on the graph. Similarity is measured through **distance**.
2. The idea: if a point lies in a certain spot, it's similar to the points around it. Like how where you live says something about you.
3. Pick the nearest few points (3, 5, or any number you choose). Say you pick 3.
4. Look at those 3. If 2 of them got placed, you say **yes, placed**, because most of the closest students got placed, so this one will too.

This logic is called **K-Nearest Neighbours (KNN)**, which gets its own videos later. The idea is very simple.

### What to remember

- Until the new point arrived, **nothing was done.** The algorithm just sat there holding the data.
- When the new point arrived, it found the neighbours, looked at their results, and declared the answer.
- There is **no training or learning step** in instance-based learning. You just hold the data and look at the nearby points when a new one arrives.

---

## 5. Model-based learning

### How it works

Same problem, same graph. But now the algorithm looks at the data points and tries to find a **mathematical function** behind them.

It draws a **boundary** (a line) between the two groups. The boundary says: any point on this side will be placed, and any point on that side will not. The model learned this by training on the data.

Many ML algorithms use this approach. They find a **mathematical relationship between input and output.** For a classification problem, what you get is a **decision function** or **decision boundary**, and you use it to classify any new point.

### The good part

You **don't need the training points anymore.** After training, you only have the decision function. When a new point comes:

- If it's on this side, placed.
- If it's on that side, not placed.

You never looked at the data points again. You found the line that separates placed students from not placed, and that line is the whole idea behind model-based learning.

---

## 6. Examples

- **Model-based:** linear regression, logistic regression, SVM, and many more.
- **Instance-based:** KNN, and a few others (RBF networks is one the video mentions). There are far fewer instance-based algorithms.

---

## 7. Differences between the two

**1. Data preparation**
Needed in both. In both cases you have to clean the data, remove outliers, and convert text data into numbers (encoding). Data processing has to be done properly either way.

**2. Model parameters**
In model-based learning you get a **model**, and a model is defined by **parameters**. For example, a linear equation has a slope and an intercept, and a neural network has weights. In instance-based learning there is no model, so no parameters.

**3. What happens during training**
- Model-based: the algorithm trains and discovers patterns during training.
- Instance-based: it does nothing during training. Learning is **postponed until a new point comes in to be scored.**

**4. Focus**
In model-based learning, the whole focus is on **finding the rule**: what line or rule can I use to tell apart who will be placed and who won't? You're after the rule, not the individual students.

**5. When it generalises**
- Model-based: generalises **before** seeing any new point. The rule doesn't depend on the incoming point. Whatever new point comes, the same rule is used.
- Instance-based: generalises **only when a new point arrives.** Each new query point is compared with the training data, and the answer depends on the training points near it.

**6. Training data afterwards**
- Model-based: you can throw the training data away after training. It makes no difference.
- Instance-based: you must **always keep the training data**, because all the logic depends on it.

**7. Storage**
- Model-based: you only store the rule. It's a small thing, so storage is tiny, and predicting for a new point takes very little time.
- Instance-based: you keep all the training data. If you have 1 GB of training data, you need 1 GB of storage all the time. It's storage heavy.

**8. Lazy learning**
Instance-based learning is also called **lazy learning**, because during training the model does nothing and just sits quietly.

---

## 8. Summary

| | Instance-based | Model-based |
|---|---|---|
| Approach | Memorises the data | Finds the underlying rule |
| During training | Just stores the data | Learns a model with parameters |
| New point | Compares it with stored points (neighbours) | Applies the learned rule |
| Training data later | Must always keep it | Can throw it away |
| Storage | Heavy | Light |
| Also called | Lazy learning | |
| Example | KNN | Linear regression, logistic regression |

Going forward, when you study any algorithm, you should be able to say which of the two it is.
