# Flight Delay Prediction

A Jupyter notebook that looks at U.S. domestic flight data from 2015 and builds a model that predicts **how many minutes a flight will be delayed at take-off**.

It is a learning project. The goal is to show each step of building a prediction model clearly, not to get the most accurate result possible.

---

## What this project does

The notebook answers three questions:

1. **Which airlines are most and least punctual?** It compares the 14 U.S. airlines by average delay and by how often they have long delays.
2. **Do airports and routes matter?** It checks whether some departure airports or routes are delayed more often than others.
3. **Can we predict a delay?** It trains regression models on data from early January 2015 and tests them on the last week of January.

### Main findings (January 2015)

- Most flights leave on time. The average departure delay is about **11 ± 7 minutes**, but a few flights are delayed by many hours.
- **Hawaiian Airlines** and **Delta** were the most punctual. **SkyWest** ranked last.
- Arrival delays are usually **smaller** than departure delays, because planes make up some time in the air.
- Some airports, such as Denver, Chicago and New York, have more late departures. Others, such as Portland and Oakland, are mostly on time.
- Without **regularization** (Ridge regression), the model overfits badly and gives poor predictions on new data.

---

## Project files

| File | What it is | In Git? |
|---|---|---|
| `predicting-flight-delays-tutorial.ipynb` | The notebook with all the analysis, charts and models | Yes |
| `flights.csv` | One row per flight: about 5.8 million flights in 2015 (~590 MB) | No (too large) |
| `airlines.csv` | Airline codes and full names (e.g. `UA` → United Air Lines) | No |
| `airports.csv` | Airport codes, names, cities and map coordinates | No |
| `.gitignore` | Tells Git to skip the `.csv` data files | Yes |

> **The data files are not stored in this repository.** All `.csv` files are excluded by `.gitignore`, mainly because `flights.csv` is larger than GitHub allows. Each person downloads them separately (see below).

---

## Getting started

### 1. Get the code

```bash
git clone https://github.com/Mariam1ecsj/flight-delay-ml.git
cd flight-delay-ml
```

### 2. Download the data

The data is the **"2015 Flight Delays and Cancellations"** dataset from the U.S. Department of Transportation, published on Kaggle:

<https://www.kaggle.com/datasets/usdot/flight-delays>

Download it, unzip it, and you will get `flights.csv`, `airlines.csv` and `airports.csv`.

The notebook reads the files from a folder called `input` **one level above** the project folder (`../input/flights.csv`). Choose one:

- **Option A:** put the three files in `../input/`:
  ```
  parent-folder/
  ├── input/
  │   ├── flights.csv
  │   ├── airlines.csv
  │   └── airports.csv
  └── flight-delay-ml/
      └── predicting-flight-delays-tutorial.ipynb
  ```
- **Option B:** put the files in the project folder itself, then in the notebook replace every `'../input/` with `'./`.

### 3. Install Python packages

You need **Python 3**. Using a virtual environment is recommended:

```bash
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install jupyter pandas numpy scipy scikit-learn matplotlib seaborn
```

The airport maps also need **Basemap**, which is easiest to install with conda:

```bash
conda install -c conda-forge basemap
```

### 4. Run the notebook

```bash
jupyter notebook predicting-flight-delays-tutorial.ipynb
```

Then choose **Run → Run All Cells**. The first cell that loads `flights.csv` takes some time and needs a few GB of free memory.

---

## Known compatibility issues

The notebook was written in 2017, so a few lines need small changes on current library versions:

| Error / symptom | Cause | Fix |
|---|---|---|
| `AttributeError: 'DataFrame' object has no attribute 'append'` | Removed in pandas 2.0 | Use `pd.concat([a, b])` instead of `a.append(b)`, or install `pandas<2` |
| `hist() got an unexpected keyword argument 'normed'` | Renamed in matplotlib | Replace `normed=True` with `density=True` |
| `ModuleNotFoundError: mpl_toolkits.basemap` | Basemap not installed | `conda install -c conda-forge basemap`, or skip the map cells |
| `FileNotFoundError: ../input/flights.csv` | Data in a different place | See step 2 above |

The easiest way to avoid most of these is an older environment, for example `pandas<2` and `matplotlib<3.8`.

---

## How the notebook is organized

| Section | What happens |
|---|---|
| **Preamble** | Loads the data, shows the columns and missing values, and maps all airports |
| **1. Cleaning** | Keeps only January 2015 (to run faster), converts times, removes unused columns and rows with missing values |
| **2. Comparing airlines** | Delay statistics per airline, delay categories (on time / small / large), ranking of airlines |
| **3. Take-off vs landing** | Compares departure and arrival delays |
| **4. Airports and routes** | Delays by departure airport and by route (A → B) |
| **5 – 6. Modeling** | Three models, each more general than the last (see below) |
| **Conclusion** | Summary and ideas for next steps |

### The three models

All three models predict the **departure delay (minutes)** from the **scheduled departure time**, plus other details depending on the model:

1. **One airline, one airport:** a simple starting model (American Airlines only). Shows problems such as too little data and extreme delays.
2. **One airline, all airports:** a single model for every airport an airline serves. Compares linear and polynomial regression and adds **Ridge regularization** to prevent overfitting.
3. **Accounting for destinations:** also uses the destination airport.

Each model is trained on early-January flights and **tested on the last week of January**. Results are reported as **MSE** (mean squared error) and as the share of predictions that are off by more than 15 minutes.

---

## Key columns in `flights.csv`

| Column | Meaning |
|---|---|
| `YEAR`, `MONTH`, `DAY`, `DAY_OF_WEEK` | Date of the flight |
| `AIRLINE` | Airline code (see `airlines.csv`) |
| `ORIGIN_AIRPORT`, `DESTINATION_AIRPORT` | Airport codes (see `airports.csv`) |
| `SCHEDULED_DEPARTURE`, `SCHEDULED_ARRIVAL` | Planned times, written as `HHMM` (e.g. `0530` = 5:30 am) |
| `DEPARTURE_TIME`, `ARRIVAL_TIME` | Actual times |
| `DEPARTURE_DELAY`, `ARRIVAL_DELAY` | Delay in minutes (negative means early) |
| `DISTANCE` | Distance in miles |

Full column descriptions: [Bureau of Transportation Statistics](https://www.transtats.bts.gov/DL_SelectFields.asp?Table_ID=236&DB_Short_Name=On-Time).

---

## Glossary (for non-technical readers)

- **Regression:** a method that predicts a number (here, minutes of delay) from other information.
- **Polynomial regression:** regression that can follow curves, not just straight lines.
- **Overfitting:** when a model memorizes its training data and then predicts badly on new data.
- **Regularization / Ridge regression:** a technique that keeps a model simpler so it predicts new data better.
- **Training / test set:** data used to build the model / separate data used to check how well it works.
- **Cross-validation:** testing a model several times on different slices of the data to get a reliable score.
- **MSE (mean squared error):** the average of the squared prediction errors. Lower is better. Its square root is roughly "how many minutes off" a typical prediction is.

---

## Ideas for next steps

- Use the full year instead of only January.
- Add features such as day of week, month, weather and holidays.
- Try other models: Lasso, Elastic Net, random forests or gradient boosting.
- Predict *whether* a flight will be delayed (yes/no) instead of by how many minutes.

---

## Credits

- **Notebook:** based on *"Predicting flight delays [Tutorial]"* by Fabien Daniel (September 2017), published on Kaggle.
- **Data:** U.S. Department of Transportation, Bureau of Transportation Statistics, via Kaggle.
