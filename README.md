# Estimating daily air quality from pollutant readings

Introduction to Machine Learning · Namal University, Mianwali

We compared Random Forest and Gradient Boosting on daily air quality data. We trained the models on 2018–2024 records and evaluated them on 2025 records. We also tried an LSTM during the course project. The [published notebook](AQI_Prediction_Source_Code.ipynb) contains the two tree models.

## What the models estimate

The notebook calculates a sub-index for each of PM2.5, NO₂ and SO₂, then takes the highest of the three as the daily AQI. The models receive those same three readings along with the previous row’s readings.

That distinction matters. To estimate Monday’s AQI, the model already needs Monday’s pollutant readings. The scores show how closely the models approximate the formula on later records. They do not measure how well we could forecast Monday’s air quality on Sunday.

## Running the notebook in Colab

1. Open the notebook in Google Colab and choose **Runtime → Run all**.
2. Upload an Excel workbook with the columns `Date`, `Temperature`, `Humidity`, `NO2`, `SO2` and `PM2.5`. The input workbook is not included.
3. Use one row per day in date order, with records before and during 2025. The notebook shifts by one row, so check for missing days first.
4. Review the plots and scores. Colab downloads the estimates as `Predicted_AQI_2025.xlsx`.

For a next-day forecast, I would use only readings available by the previous day, handle missing data without looking ahead and compare the model with a simple baseline that repeats yesterday’s AQI.

## Course submission

- [Project Report](AQI_Prediction_Project_Report.pdf.pdf)
- [Prediction Results](AQI_Prediction_Results.pdf.pdf)

## Project Team

- Muhammad Usman Shah
- Muhammad Wajid Jamal
- Asmat Ullah Khan

**Supervisor:** Dr. Farrukh Qureshi  
**Institution:** Namal University, Mianwali, Pakistan
