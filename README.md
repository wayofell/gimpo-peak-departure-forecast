# Gimpo Airport peak boarding hour forecast

Can historical boarding counts identify tomorrow's busiest hours for domestic departures from Gimpo Airport (GMP)? This project compares a Random Forest classifier with a rule based on the same hour one week earlier. I ran the analysis in Kaggle. [Kaggle notebook](https://www.kaggle.com/code/wayofell/gimpo-peak-departure-hours)

## Results

Both methods were scored on the same 5,837 hours in 2025. Of those, 869 had at least 2,093 boarding passengers.

| Method | Precision | Recall | F1 | False alerts | Missed peaks |
| --- | ---: | ---: | ---: | ---: | ---: |
| Previous week | 0.656 | 0.647 | 0.651 | 295 | 307 |
| Random Forest | 0.747 | 0.609 | **0.671** | 179 | 340 |

Random Forest improved F1 by 0.020 and produced 116 fewer false alerts. It missed 33 more genuine peak hours. Boarding counts from the same hour 7 and 14 days earlier had the highest permutation importance. The label measures boarding volume. Assessing terminal queues would require separate observations. [Confusion matrices](results/test_confusion_matrices.png) · [Test metrics](results/test_metrics.csv) · [Feature importance](results/feature_importance.csv)

![Heatmap of mean 2023 boarding counts by weekday and departure hour at Gimpo Airport](results/passenger_heatmap_2023.png)

## Data and method

- The Korea Airports Corporation publishes hourly boarding counts by airport, date, hour, service type, and direction. This project uses the January 2023–December 2025 snapshot for Gimpo domestic departures. [Official dataset](https://www.data.go.kr/data/15166730/fileData.do)
- The notebook uses the 16 hours beginning at 06:00 through 21:00 KST, selected by their coverage in 2023. A peak is an hour with at least 2,093 boardings, the 75th percentile of those 2023 observations. The threshold stays fixed across all years.
- The baseline uses the same hour's observed count 7 days earlier. The forest uses hour, weekday, month, and the counts 7 and 14 days earlier. Both methods are compared on hours with both historical values.
- The forest trains on 2023, selects its depth and minimum leaf size on 2024 F1, and refits on 2023–2024 before the 2025 evaluation. [Run settings and splits](results/run_summary.json) · [Validation scores](results/validation_scores.csv)

## Run on Kaggle

1. Import the notebook into Kaggle Notebooks or copy the linked Kaggle run. [Notebook file](gimpo_peak_departure_hours.ipynb) · [Kaggle notebook](https://www.kaggle.com/code/wayofell/gimpo-peak-departure-hours)
2. Attach the dataset using **Add Input**. The notebook expects the file at `/kaggle/input/datasets/wayofell/south-korea-hourly-airport-passenger-data/Korea_Airports_Hourly_Boarding_Passengers_20251231.csv`. [Dataset on Kaggle](https://www.kaggle.com/datasets/wayofell/south-korea-hourly-airport-passenger-data)
3. Run all cells on CPU. The outputs appear in `/kaggle/working/results`. To keep them with a notebook version, select **Save Version → Save & Run All**. [Kaggle Notebooks documentation](https://www.kaggle.com/docs/notebooks)

## Project materials

- [Korean research report (PDF)](docs/gimpo-peak-hours-report-ko.pdf)
- [Korean presentation (PDF)](docs/gimpo-peak-hours-slides-ko.pdf) · [Editable slides with speaker notes (PPTX)](docs/gimpo-peak-hours-slides-ko.pptx)
- [Hour-level predictions (CSV)](results/test_predictions.csv)
