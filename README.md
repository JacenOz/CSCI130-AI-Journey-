# CSCI130-AI-Journey
My journey learning AI at NDSCS

## Week 1: Environment Setup and Simple Reflex Agent

### What I Learned
This week, I set up my development environment with Python, VS Code, and Git. I also built my first "AI" program: a simple reflex agent. Even though I have used Python before for projects like my stream automation scripts, this project highlighted how a basic program can be classified as a reflex agent if it takes percepts (like the time of day and user input) and maps them directly to actions (responses) without any memory or learning capabilities. It is the foundational building block of agent design.

### Challenges
The main challenge was making sure the environment setup was clean and properly documented with screenshots for the assignment. I also had to think carefully about how to expand the reflex agent's rule base to catch more mood keywords so it felt slightly more responsive to different user inputs, ensuring it still followed strict `if/elif` heuristic logic.


# Forecasting Capstone - Unit 8 (Part 2)
**Name:** Jacen Osborn

## Full Results (Unit 7 & Unit 8 - Sorted Best to Worst)

| Rank | Model | Features | Week | Test MAE |
|---:|---|---|---|---:|
| 1 | Big Neural Network (128/64) | Time + 7 weekday flags | Unit 8 | 6.47 |
| 2 | Small Neural Network (32/16) | Time + 7 weekday flags | Unit 8 | 6.58 |
| 3 | Linear Regression + Day of Week | Time + 7 weekday flags | Unit 7 | 6.59 |
| 4 | Seasonal Naive Baseline | Same weekday last week | Unit 7 | 8.99 |
| 5 | Naive Baseline | Yesterday's value | Unit 7 | 14.25 |
| 6 | Small Neural Network (32/16, time only) | Time only | Unit 8 | 14.57 |
| 7 | Linear Regression (time only) | Time only | Unit 7 | 14.58 |
| 8 | Average Baseline | Training set mean | Unit 7 | 28.59 |

---

## Part 4 - The Verdict

### 4.1 Did the neural network win?
On paper, the neural networks finished slightly ahead of the straight line from Part 1, with the 128/64 network scoring 6.47 and the 32/16 network scoring 6.58 compared to 6.59 for linear regression with day-of-week features. Even though 6.47 is technically the lowest number in the table, I do not think the neural network really won in a meaningful way. The small network only beat linear regression by 0.01, and even the bigger network was only 0.12 ahead. Given that the irreducible noise floor for this dataset sits right around 6.4, all three models with weekday features are already hitting the ceiling of what can actually be predicted. With only 65 days in the test set and random weight initialization during training, a neural network's MAE can easily shift by a tenth of a point from one run to the next just by chance. That tiny gap is noise, not proof that deep learning learned something the linear model missed. In practice, this is a tie, and the straight line is still the better tool here because it gets essentially the same result instantly and gives the exact same answer every time you run it.

### 4.2 What actually made the difference?
Looking at my numbers side by side makes it obvious that the features mattered far more than the model:

- Small neural network with weekday features: **6.58** (and **6.47** for the bigger network)
- Small neural network without weekday features: **14.57**
- Linear regression with weekday features: **6.59**

Switching from a basic linear equation to a multi-layer neural network barely moved the error at all when both models had the weekday columns. Taking those seven weekday columns away, however, caused the neural network's error to more than double to 14.57, landing right next to the Part 1 time-only linear regression at 14.58 (and worse than the simple naive baseline at 14.25). The real jump in accuracy came from giving the model the repeating weekly pattern directly in the data. On a real project, this tells me to spend most of my time up front exploring the data, checking for cycles or calendar patterns, setting strong baselines, and building useful features. Trying to fix weak inputs by throwing a heavier model at them is mostly a waste of time compared to getting the data representation right first.

### 4.3 When would you reach for the network?
Comparing Assignment 5's convolutional neural network (CNN) with this forecasting capstone makes the boundary between simple models and neural networks much clearer. In Assignment 5, the CNN worked on raw image pixels, which are high-dimensional and unstructured. There is no easy way to hand-craft a handful of spreadsheet columns that capture edges, shapes, and visual patterns across an image. A CNN wins there because it can automatically build layered features straight from pixels, something linear regression cannot do. This forecasting problem is the complete opposite. It is a small, structured tabular dataset with only 300 training rows and a clean additive pattern made of a gradual upward trend, a repeating 7-day cycle, and random noise. Once the day of the week is represented in the input columns, a simple linear model can capture the entire structure cleanly without needing hidden layers or hundreds of training epochs. Going forward, I would reach for a neural network when working with large, unstructured, or deeply nonlinear data like images, audio, or text, and stick with simpler statistical models first when dealing with small, structured tabular datasets.
