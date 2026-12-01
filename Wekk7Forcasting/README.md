# Week 7: Order Volume Forecasting

Jacen N Osborn  
CSCI 130: Introduction to Artificial Intelligence

## MAE Comparison

| Model | MAE |
| :--- | ---: |
| Average Baseline | 28.59 |
| Naive Baseline | 14.25 |
| Seasonal Naive Baseline | 8.99 |
| Linear Regression (Time Only) | 14.58 |
| Regression + Day of Week | 6.59 |

## Answers

### 1.2 Yearly plot vs. 30-day plot
When you zoom into the first 30 days, you can clearly see a repeating 7-day wave where orders go up during the week and drop off on the weekends. On the full-year plot, all 52 of those weekly cycles get squished together on the x-axis, so instead of looking like a clean wave, it just looks like thick, messy noise around a line going up.

### 1.3 Why hold back the last 65 days?
We hold back the last 65 days so we can test the models on data they have never seen. If we tested on all 365 days, the model would just be graded on data it already trained on, which does not actually tell us how well it predicts future orders.

### 2.3 Which baseline won and why?
Seasonal naive won with an MAE of 8.99, easily beating the naive baseline (14.25) and the average baseline (28.59). It had a big advantage because it looked back 7 days to the exact same day of the week. The average baseline was way off because it ignored the upward trend over the year, and the regular naive baseline compared different weekdays against each other. Seasonal naive stayed close to the current trend while also lining up with the weekly cycle.

### 3.2 Why did the regression lose?
My linear regression scored 14.58, which lost to both the naive baseline (14.25) and seasonal naive (8.99). A straight line through time only knows that orders are trending upward over the year. It has no way to see the 7-day wave from the 30-day plot, so it just cuts straight through the middle of it, guessing too low on busy midweek days and too high on quiet weekends.

### 4.2 Finding the ceiling
After adding the day-of-week columns, the MAE dropped to 6.59. That is only 0.59 away from the 6.0 noise floor. Since the random noise is impossible to predict by design, this tells me there is basically no room left to improve. Trying to build a fancier model on this data would not beat the noise and would probably just end up overfitting it.