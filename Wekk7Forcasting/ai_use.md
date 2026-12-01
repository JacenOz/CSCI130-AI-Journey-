# AI Use

**What I asked for:**
I used an AI assistant to double-check my NumPy slicing syntax for the naive and seasonal naive baselines and to help me format the Markdown table in my README.

**One suggestion I refused:**
It suggested adding an extra matplotlib plot at the end to overlay all five model predictions on top of the actual test data. I skipped it because the prompt only asked for the two plots in Part 1 and the MAE numbers, and I did not want to clutter the notebook.

**One thing I still cannot explain:**
I get why adding the seven day-of-week columns lets the model learn the weekly pattern, but I still cannot fully explain the linear algebra happening inside `np.linalg.lstsq` or why `rcond=None` needs to be passed in there.