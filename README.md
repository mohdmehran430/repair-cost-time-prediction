# repair-cost-time-prediction
Python EDA and ML projects for mobile repair business analytics, revenue prediction, repair time estimation, and customer insight analysis 
[project2_readme_complete.md](https://github.com/user-attachments/files/30215575/project2_readme_complete.md)
# Repair Cost & Time Prediction

A machine learning project that predicts repair cost and repair time for mobile devices.

## Project Goal
Build a model that estimates repair cost in AUD and repair time in minutes.

## Business Value
- Faster customer quotes
- Better technician planning
- More accurate repair duration estimates
- Improved customer satisfaction

## Tech Stack
Python, Pandas, NumPy, scikit-learn, Joblib, Streamlit

## Dataset
- 480 repair records
- Features: device_brand, device_model, issue_type, severity, warranty, previous_repairs, device_age_months

## Targets
- repair_cost_aud
- repair_time_min

## Model Used
Two Random Forest Regressor models:
- cost prediction
- time prediction

## Performance
- Cost MAE: 17.70
- Cost RMSE: 22.09
- Cost R2: 0.8616
- Time MAE: 6.93
- Time RMSE: 8.66
- Time R2: 0.8536

## Files
- data/repair_prediction_dataset.csv
- src/train_project2.py
- app/streamlit_app.py
- models/cost_model.pkl
- models/time_model.pkl
- outputs/model_metrics.csv

## Run
```bash
python src/train_project2.py
streamlit run app/streamlit_app.py
```
