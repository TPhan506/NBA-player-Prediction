# NBA player points prediction

Machine learning project that predicts NBA players' single game points using historical performances

DATA:
Player game logs were downloaded using 'nba_api' and saved as CSV files in a local folder

-training: 2021-22 and 2022-23
-Validation: 2023-24
-Testing: 2024-25

APPROACH:
Features included
  -Recent and up to date scoring averages
  -Recent 2pt, 3pt, and free throw attempts
  -historical shooting percentages on the season
  -recent and season-to-date minutes
  -home court status
  -opponent points allowed over previous 10 games

RESULTS:
22,194 eligible player-games from the 2024-25 season

OVERALL MAE - Model 4.66 points | 5 Game average baseline 4.86 points
Highscorer MAE - Model 6.5 points | 5 Game average baseline 6.94 points

VISUALIZATION:
notebooks includes
  Model vs baseline MAE
  average avtual vs predicted scoring
  prediction error group by changes in playing time
  counts of predictios in absolute error ranges


LIMITATIONS
Unexpected changes in plahing time can produce large errors
Injuries, lineup changes, and teammate availabiity are not modeled
exceptional scoring performances are difficult to predict
direction accuracy is measured against historacl average


## How to Run

1. Clone the repository:

```bash
git clone https://github.com/TPhan506/NBA-player-Prediction.git
cd NBA-player-Prediction
```

2. Install the required dependencies:

```bash
pip install -r requirements.txt
```

3. Open `NBA.ipynb` using Jupyter Notebook or Visual Studio Code.

4. Run all notebook cells in order.

The historical NBA datasets are automatically downloaded using `nba_api` and stored in the local `data/` directory. Previously downloaded datasets are reused.

## Project Structure

- `NBA.ipynb` — Main machine learning pipeline, including data collection, preprocessing, feature engineering, model training, predictions, and evaluation.
- `requirements.txt` — Required Python packages.
- `README.md` — Project overview, instructions, results, and limitations.

## Dependencies

- Python
- pandas
- NumPy
- scikit-learn
- nba_api
- Matplotlib
- Jupyter Notebook

Future improvements
Incorporate information avaiable before games about player availability and expected roles
improve minute predictions
compare linear regression with other models
evaluate performance across additional seasons
