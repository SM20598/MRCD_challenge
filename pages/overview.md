# MRCD-Challenge

The Mobile Robot Campus Dataset (MRCD)-Challenge is a novel outdoor SLAM competition built around the MRCD data set, which features a collection of data sequences for pedestrian robot applications. MRCD was recorded at a university campus environment during different weather settings, thus offering a large variety of challenges for outdoor SLAM. With the MRCD-challenge we hope to contribute to the ongoing development of robust outdoor SLAM algorithms and to encourage researchers and practioners in competing with their own algorithms.

For more information on the MRCD dataset, please visit https://sm20598.github.io/MRCD/

## How to participate?
1. Download the according data sequences from our website https://sm20598.github.io/MRCD/download/.

2. Save your trajectory estimate in a `csv` file. We expect TUM format. The file should have 8 columns in total with the order below. Note that the first row is skipped during evaluation (we expect the columns names in the first row):

```
timestamp x y z q_x q_y q_z q_w
```

3. Upload `csv` files for all sequences. The names of all files follow the convention `est_{SEQUENCE_NAME}.csv`. The names of all sequences are:

- alley_fast
- alley_loop
- grove_clockwise
- grove_counterclockwise
- town_clockwise
- town_counterclockwise
- town_courtyard
- town_trees

We expect the following data for each submission

- Name of the particpant
- Name of your algorithm
- Algorithm Type (e.g. VISLAM, LISLAM, etc.)

# Evaluation
Each estimated pose of your trajectory is compared against the continuous ground truth at the estimated timestamp. At the end, we calculate the overall Absolute Trajectory Error. For further information on the error calculation, we refer to our paper https://sm20598.github.io/MRCD/paper
