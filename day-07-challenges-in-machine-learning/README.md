# Day 07: Challenges in Machine Learning

## Intro

So far the series has covered what ML is, how it differs from deep learning, and the types of ML. Next comes coding and using data to build models. But first, this video gives you an idea of the **challenges** you'll face later, in the coming videos and in your career, whenever you work on an ML project.

The speaker lists 10 important points.

---

## 1. Data collection

ML is all about learning from data. If you don't have data, there's no point in doing ML.

- **In a course or a small college project,** data is easy to get. It comes as CSV files from websites, or from your teacher.
- **When you work for a company,** data collection (gathering) is quite difficult. There are two ways: use your company's own data, or do **web scraping.**
- Even then there are challenges. For example, with scraping you use code to pull a lot of data from someone else's website, and many things can go wrong. (Both ways will be covered later.)

The takeaway: if you don't have ready-made data, getting it is a hard part of ML.

---

## 2. Insufficient (and unlabelled) data

**Not enough data**

Imagine two algorithms: algorithm A is really good, algorithm B is not as good. Which one performs better?

The video mentions a study by some researchers who were building a model to decide where words that sound alike (like "to" and "too") should be used. They created a very large dataset, and then tried many different algorithms on it. Some algorithms were very good and some weren't. But what they found: **when you have a huge amount of data, it hardly matters which algorithm you use.** All of them perform well.

This is called the **unreasonable effectiveness of data.**

But not everyone has that much data. Usually we have small or medium amounts. The point is that data matters a lot.

**Unlabelled data**

For something like image classification, getting images is easy. You can use an API, free image websites, or scrape Google. But someone has to **label** them: "this image has a cat, this one has a dog." That takes a person sitting and doing it.

So the first two challenges are about data: how easily you can get it, whether it's enough, and whether it's labelled. These questions will bother you a lot in the future.

---

## 3. Non-representative data

Sometimes the data you use only tells **part of the story.**

**Example (linear regression):** you have only a small amount of data, so you draw a line that fits it best. But your data wasn't the complete data. If you had the complete data, the line would look different. You picked this model because you didn't have enough of it, but the right model was something else.

In simple words: you're solving an ML problem, but your data only tells part of the story of the problem.

**Example (cricket survey):** you want to find out which team will win the T20 World Cup. You run the survey only in India, and most people say India will win, because people are biased towards their own team.

To get a proper picture you should survey in **every country whose team is playing.** Surveying only in India means the data doesn't represent the problem properly, and that hurts your result. The video calls this one **sampling noise.**

**Sampling bias:** sometimes you collect data from everywhere and it still goes wrong. Say you ask people in every country who will win, and everyone says India. Why? Many Indians live in other countries too. So even with a large dataset, you didn't sample properly, and not everyone got an equal chance.

What you should have done: ask 100 Indians, 100 Pakistanis, 100 Australians, and so on, so that each country's sample is made of its own people.

If the representation in your data is wrong, your results won't come out right.

---

## 4. Poor quality data

Your data may have a lot of noise and outliers, missing values, or different formats mixed together. Cleaning all this takes a lot of effort.

The video says that roughly **60% of the time** in an ML project goes into fixing data quality (his example: about 8 months out of a year). That's because if the data quality isn't right, no ML algorithm can do anything. The algorithm relies on the data, and if the data isn't in the right format and quality, the results won't be right.

Fixing messy data and turning it into proper data is a very important part of a data scientist's job, and it'll be covered a lot later.

---

## 5. Irrelevant features

Features are the columns of your data. Some columns don't contribute anything to your problem. They have no meaning for it, and they're just sitting there. That's a problem too.

There's a famous line in ML: **"garbage in, garbage out."** If you feed useless features, you get useless output.

**Example:** you're organising a marathon and messaged many people to take part. You have data on each person: weight, height, age, location. You want to predict who will actually come.

- Weight, height and age say something about someone's fitness, so they're useful.
- **Location** says nothing about fitness. South India people aren't fitter than Noida people, and even if someone claims it, you can't rely on it.

So location adds no value, and it's better to remove it.

**Combining features:** sometimes you turn two features into one. For example, take weight and height and convert them into **BMI**, one value that tells the story of both. This is called **feature engineering.**

Which columns to keep and which to drop is a very hard decision, and you learn it with experience.

---

## 6. Overfitting

You train an ML model on some data, and the model **memorises** that data. It doesn't understand the story behind it, it just holds on to the details. When you give it new data, it performs badly, because it only knows the old data.

This is a huge challenge in ML. Whenever you study an algorithm, always keep in mind when it will overfit.

**Human example:** the speaker went to a movie in Gurgaon, asked the ticket price, and was told ₹500. He decided "everything in Gurgaon is expensive." That's not true. He saw one thing and generalised it to everything. Humans do this a lot, and overfitting is the same mistake.

**On a graph:** you have some data points, and the model creates a function that touches every training point. That clearly shows overfitting. The right fit would have been a smoother line that follows the general trend. The model got too serious about the training data and stuck to it, so new points don't give good results.

The speaker adds that when he first did ML, he was very happy to see **100% accuracy.** That's the kind of result you have to be careful about. Ways to reduce overfitting will be covered later.

---

## 7. Underfitting

The opposite of overfitting. Here you don't think enough and just build a very simple model.

For example, the data points follow a pattern, but your model is too simple to capture it. A model like that gives poor results.

When working on ML problems, always keep both overfitting and underfitting in mind.

---

## 8. Software integration

When you work on an ML problem (a loan default prediction algorithm, a recommendation system, anything), the goal is to **help a user.** And it will do that as part of some software. ML doesn't come separately, it lives inside software.

So after building the model, the second important job is to **integrate it into the software.** That's not easy.

- Software runs on many platforms: Windows, Android, Linux, old operating systems, desktop OSes, server OSes.
- You may not make the platform decisions, but you have to contribute to getting the model into the software.
- Many platforms don't support ML well. **Java** is a very popular language, but ML doesn't work very stably in it. **JavaScript** runs the whole front end of the web, and TensorFlow only recently came out with a JavaScript library.
- If you want ML inside something like a washing machine or a train, there's a lot of handling to do.

Making an ML model work properly on every platform is a big challenge, and the libraries often don't work well with each other. It may get easier in 5 to 10 years.

**The speaker's advice:** don't be satisfied with just building a model. Make a **product** that users can actually use. Put it on a website, convert it into an Android app, and so on.

---

## 9. Offline learning and deployment

From the earlier videos: in offline (batch) learning, the model is trained once and put on the server, and then it doesn't update. To update it, you bring it back offline, retrain it, and upload it again. That whole process has many problems.

If you want the model to update itself on the server, that's online learning, which is a bit more difficult.

**Deployment** itself is a very hard job. Cloud providers like AWS offer services that let you apply ML and give it to your users. But honestly, it's still not as smooth as it is for regular software. Once you're in production, you have to do real-time monitoring and more, which takes effort. It probably needs some improvement from the computer science side, and may get better in 5 to 10 years.

---

## 10. Cost involved

The speaker didn't understand this one until his own models were deployed.

If you work at even a slightly large scale, for example you're building a product for a big company, and 10,000 or 1 lakh users are using the software, your ML model is running all the time, and you can't imagine where all the costs will come from.

A paper (linked in the video's description) covers this: researchers build ML models happily and get great results, but when the models are moved to a server, many **hidden costs** show up, so much that a company won't allow many things. Since ML on servers is a new technology, nothing is optimised yet, so cost is a big challenge.

**What to do after learning ML:** take one more step. Turn your ML model into a proper software product, deploy it on a server, and give it to active users. That way you get the experience of both building and running a product. This is the biggest challenge in ML today.

A dedicated field has come up around this, called **MLOps** (machine learning operations). It's the same idea as DevOps for regular software: you put the product on a server and handle its running and costs. It's still a very new, growing field, so the speaker suggests paying some attention to it.
