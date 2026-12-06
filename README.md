# DATA1030_final

This project predicts LLM performance on Epoch AI's Chess Puzzles v2.0.0 using public model metadata.

Run [the final notebook](src/final_presentation.ipynb) for data exploration, preprocessing, model comparison, evaluation, and feature importance. The notebook includes saved outputs and notes for the final presentation.

The [chess dataset column descriptions](data/chess_v2_model_versions_description.txt) document every column in `data/chess_v2_model_versions.csv`, including measurement units and categorical values. The [dataset builder](src/build_chess_dataset.py) recreates the joined CSV from the saved raw data.

Generated plots are in [figures/](figures/), model scores and predictions are in [results/](results/), and the midterm report and presentation rubric are in [report/](report/).
