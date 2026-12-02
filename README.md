# EWR Airport Security Wait Time Predictor

**[View the full report](https://davfinch3.github.io/airport_wait_time/airportBusyPredictor.html)**

I can't stand waiting in long lines. Airport security lines are particularly frustrating to me, especially during peak travel times. RoadGenius states that about 130,000 passengers travel through the Newark airport every day. In 2025, nearly 50 million used the airport. With this number of passengers, one can expect long wait times at security checkpoints. The goal of this project is to answer one question: what will the security wait be at Newark Liberty International Airport (EWR) Terminal ___ on ___ at ___?

## Data
| Data | Source | Format |
|---|---|---|
| Posted security waits (what the model predicts) | [Hugging Face `digitalhen/us-airport-wait-times`](https://huggingface.co/datasets/digitalhen/us-airport-wait-times) | Structured table |
| Passenger counts by checkpoint | [TSA FOIA reading room](https://www.tsa.gov/foia/readingroom), weekly PDFs, scraped with Playwright, BeautifulSoup and pdfplumber | Unstructured (web pages and PDFs) |
| Day-ahead weather forecasts | [Open-Meteo API](https://open-meteo.com/) | Semi-structured (JSON) |
| Federal holidays | Python [`holidays`](https://pypi.org/project/holidays/) package | Python library |

Wait times cover April 1 to November 27, 2026. TSA passenger counts cover March 30, 2025 to November 28, 2026.

## Approach
- **Model:** XGBoost, using recent waits at the same terminal and hour, holidays, the weather forecast, typical TSA passenger volume, and passenger volume from the same week last year.
- **Testing:** month by month from July to November 2026. Each month is predicted using only the months before it.
- **Benchmarks:** the average wait over the last 5 days, and the typical wait for that terminal, weekday and hour.
- **Predictions:** `predict_wait(terminal, when)` uses a short-range model when recent wait data is available (up to 14 days old) and a long-range model, built on the calendar and TSA volume, for dates further out.

## Results
| Method | Average error (minutes) |
|---|---|
| **XGBoost** | **2.88** |
| Recent 5-day average | 2.95 |
| Typical week | 3.82 |

Recent waits are by far the strongest predictor. Actual passenger counts would help even more, lowering the error to 2.66 minutes, but the TSA publishes them weeks later, so they can't be used to predict ahead of time.

## Files
- `airportBusyPredictor.qmd`: the full report and code (Quarto, Python)
- `airportBusyPredictor.html`: the rendered report
- `ewr_waits_hourly.csv`: posted wait times
- `ewr_passengers.csv`: TSA passenger counts scraped from the weekly PDFs
- `ewr_weather.csv`: day-ahead weather forecasts
- `ewr_holidays.csv`: holiday calendar
- `ewr_features.csv`: the feature table used by the model

## Running it
Render with Quarto, using a Python environment that has pandas, matplotlib, xgboost, playwright, pdfplumber, beautifulsoup4, datasets, holidays and requests:

```
quarto render airportBusyPredictor.qmd
```
