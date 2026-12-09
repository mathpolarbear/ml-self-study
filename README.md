# learn ML for free

if you know a little Python and want to learn ML, here's where i'd start. there's one route through the list. everything else is there so you can pick how you want to learn.

## the roadmap

1. **fill in the gaps.** know enough Python to work with arrays and tables. brush up on linear algebra or probability when it actually slows you down.
2. **learn classical ML.** start with ISL with Python and do the labs. pick CS229 for more math or MIT 6.036 for a course with exercises. you don't need both.
3. **build something and evaluate it.** use the Inria course for pipelines and validation. take one dataset, make a baseline, and see if your model actually beats it on held-out data.
4. **learn neural nets.** start with Karpathy if you want to build one from scratch, or fast.ai if you'd rather train something first and then figure out how it works.
5. **go deeper in one direction.** language models, vision, forecasting, RL, or putting models into production. pick the one you want to build with.

## Python and math

- [Python Data Science Handbook](https://jakevdp.github.io/PythonDataScienceHandbook/) — use the NumPy and pandas chapters if getting the data into shape is taking longer than fitting the model.
- [3Blue1Brown: Essence of Linear Algebra](https://www.3blue1brown.com/lessons/vectors/) — start here if matrix multiplication feels like a rule you memorized. the visuals make it clear what a matrix is doing to a vector.
- [MIT 18.06: Linear Algebra](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/) — go here if you want a full class with problem sets. projections and least squares are especially useful for ML.
- [Harvard Stat 110: Probability](https://stat110.hsites.harvard.edu/) — lectures and practice problems for conditional probability, expectation, and distributions. do a few problems before watching another lecture.
- [Mathematics for Machine Learning](https://mml-book.github.io/) — free book to come back to for linear algebra, gradients, probability, and optimization. you don't have to finish it before starting ML.

## classical ML

- [ISL with Python](https://www.statlearning.com/) — my first pick. start with regression, classification, resampling, and regularization. the Python labs are the part i'd actually make time for.
- [Stanford CS229](https://see.stanford.edu/Course/CS229) — pick this if you want to derive the models instead of taking the formulas on faith. the archived lectures cover the fundamentals well.
- [MIT 6.036: Introduction to Machine Learning](https://openlearninglibrary.mit.edu/courses/course-v1:MITx%2B6.036%2B1T2019/about) — pick this if you want lectures, exercises, and labs in one place. it's a full course, not a checklist to finish alongside CS229.
- [Berkeley CS 189](https://eecs189.org/fa26/) — another option if you want a math-heavy course. use the public schedule and notes; some class materials may be restricted.
- [Google's ML Crash Course](https://developers.google.com/machine-learning/crash-course/) — a shorter intro if you want to see how regression, classification, and evaluation fit together before committing to a full course.

## practice and evaluation

- [Inria's scikit-learn course](https://inria.github.io/scikit-learn-mooc/) — go here for preprocessing, pipelines, cross-validation, and tuning. these are the bits that matter once you stop working through toy examples.
- [scikit-learn's common pitfalls](https://scikit-learn.org/stable/common_pitfalls.html) — read this before trusting a really good score. fitting a scaler before you split the data is an easy mistake to make.
- [UCI Machine Learning Repository](https://archive.ics.uci.edu/) — pick one dataset and run a small experiment. check the license on the individual dataset before reusing or sharing it.
- **something to build:** forecast tomorrow's value using today's as a baseline. then try ridge regression with lagged features. tune on earlier data, save the last block for one final check, and report MAE for both. if ridge loses, say so.

## deep learning

- [Karpathy: Neural Networks: Zero to Hero](https://github.com/karpathy/nn-zero-to-hero) — start with micrograd and write backprop yourself. keep going if you want to see how that turns into a small language model.
- [fast.ai: Practical Deep Learning for Coders](https://course.fast.ai/) — good if you'd rather train a model right away and then go back to see what's happening underneath.
- [Dive into Deep Learning](https://en.d2l.ai/) — book with code alongside the math. use the PyTorch examples for neural nets, optimization, and attention.
- [PyTorch: Learn the Basics](https://docs.pytorch.org/tutorials/beginner/basics/intro.html) — useful when you want a short reference for datasets, training loops, and saving a model.
- [MIT 6.S191: Introduction to Deep Learning](https://introtodeeplearning.com/) — a shorter lecture-and-lab option if you want a broad pass through deep learning first.

## pick a direction

- **NLP:** [Stanford CS224N](https://web.stanford.edu/class/archive/cs/cs224n/cs224n.1246/index.html) — a full NLP course if you want to understand embeddings, attention, and transformers in context.
- **language models with existing tools:** [Hugging Face LLM Course](https://huggingface.co/learn/llm-course/chapter1/1) — use this if you want to work with pretrained models and learn tokenization and fine-tuning without writing everything yourself.
- **language models from scratch:** [Stanford CS336](https://cs336.stanford.edu/) — more depth on tokenizers, training, and evaluation. the materials are free; larger training runs can cost money.
- **computer vision:** [Stanford CS231n](https://cs231n.stanford.edu/) — use the public notes and assignments for image classification and vision models.
- **forecasting:** [Forecasting: Principles and Practice, the Pythonic Way](https://otexts.com/fpppy/) — start here for time-series baselines and backtesting before reaching for a neural net.
- **reinforcement learning:** [Spinning Up in Deep RL](https://spinningup.openai.com/en/latest/) — start with the concepts and algorithm explanations. the example code is older.
- **production ML:** [Full Stack Deep Learning](https://fullstackdeeplearning.com/course/2022/) — what happens after the notebook: testing, deployment, and monitoring.

the learning materials here are free to access; some platforms may require an account, and bigger experiments may need paid compute. links go to the original sources.

if a link breaks or you know a better free resource, [open an issue](https://github.com/mathpolarbear/ml-self-study/issues) and say where you'd put it.

original guide text is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). linked materials have their own terms.
