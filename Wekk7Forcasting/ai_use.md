# AI Use

**What I asked for:**
I used an AI assistant to double-check my NumPy slicing syntax for the naive and seasonal naive baselines and to help me format the Markdown table in my README.

**One suggestion I refused:**
It suggested adding an extra matplotlib plot at the end to overlay all five model predictions on top of the actual test data. I skipped it because the prompt only asked for the two plots in Part 1 and the MAE numbers, and I did not want to clutter the notebook.

**One thing I still cannot explain:**
I get why adding the seven day-of-week columns lets the model learn the weekly pattern, but I still cannot fully explain the linear algebra happening inside `np.linalg.lstsq` or why `rcond=None` needs to be passed in there.


# AI Use - Unit 8 Capstone

## What I asked for
I used AI to walk through extending my Unit 7 notebook in Google Colab step by step, fix the merged import lines in the starter code, make sure the input shape switched from (8,) to (1,) for Experiment 3.2, and organize my results table and write-ups for README.md.

## One thing I refused
I did not use made-up numbers or the example MAEs from the assignment prompt. I ran all three neural network experiments in my own Colab notebook on my Part 1 split and reported the exact scores my runs produced, including the 6.47 on the bigger network even though the prompt's example got slightly worse.

## One thing in this capstone I still cannot explain
I still cannot fully explain mathematically how Adam updates individual weights across hidden ReLU layers during training, or why running the exact same architecture on the exact same 300 rows can produce slightly different MAE numbers from one run to the next.
