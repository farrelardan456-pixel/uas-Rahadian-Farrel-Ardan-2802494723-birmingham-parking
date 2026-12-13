# Birmingham Car Park Occupancy: Forecasting and Driver Redirection

| | |
|---|---|
| **Name** | Rahadian Farrel Ardan |
| **NIM** | 2802494723 |
| **Class** | LA18 |
| **Course** | Enterprise Analytics (ISYS6933003) – UAS Take-Home Project |

## Summary
Birmingham City Council's Parking Operations Manager needs to stop drivers from arriving at full car parks while other car parks in the city centre stay half empty. This project analyses 35,717 occupancy readings from 30 car parks (4 Oct – 19 Dec 2016). The descriptive analysis shows that occupancy is uneven: one car park averages 74.2 % while eight average below 40 %, and the city peaks at 14:00. A Gradient Boosting model forecasts each car park's occupancy rate 1 hour ahead with an MAE of 1.93 percentage points, 58 % lower than the seasonal-naive baseline. A Red/Amber/Green decision rule built on this forecast detects full slots with 92.9 % precision and 90.3 % recall. A what-if simulation shows that redirecting drivers from Red to Green car parks reduces full (≥ 90 %) car-park slots by 12.8 % at 30 % driver compliance.

## Dataset
- **Source:** Parking Birmingham, UCI Machine Learning Repository – https://archive.ics.uci.edu/dataset/482/parking+birmingham
- **Original provider:** Birmingham City Council
- **License:** Creative Commons Attribution 4.0 International (CC BY 4.0) on UCI; original data from Birmingham City Council under the UK Open Government Licence (OGL)
- **Citation:** Stolfi, D. (2017). *Parking Birmingham* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C51K5Z
- **Raw file:** `data/raw/dataset.csv` (1.5 MB, 35,717 rows, 4 columns)

## Key questions
| # | Type | Question |
|---|---|---|
| KQ1 | Descriptive | Which car parks have the highest average occupancy rate, and at what time of day and day of week does occupancy peak? |
| KQ2 | Descriptive | How did occupancy change from October to the Christmas shopping period in December 2016? |
| KQ3 | Predictive | Can we forecast the occupancy rate of each car park 1 hour ahead more accurately than the naive rules "same time last week" and "same as 1 hour ago"? Which factors drive the forecast? |
| KQ4 | Prescriptive | Which car parks and time slots should receive a "nearly full – redirect" action, and how many congested slots and vehicles can be redirected if drivers follow the signs? |

## Dashboard
- **Live link (GitHub Pages):** `https://farrelardan456-pixel.github.io/uas-Rahadian-Farrel-Ardan-2802494723-birmingham-parking/dashboard/dashboard.html`
- **File in repository:** [`dashboard/dashboard.html`](dashboard/dashboard.html)
- Screenshots: `dashboard/screenshots/`

## Repository structure
```
├── README.md
├── report/                 Final report (PDF/DOCX) + figures used in the report
├── notebook/               2802494723_analysis.ipynb
├── dashboard/              dashboard.html + screenshots/
├── data/raw/               original UCI file (unchanged)
├── data/processed/         cleaned data, model results, predictions, scenarios
├── pipeline/               data_pipeline.png
└── requirements.txt
```

## How to run the notebook
**Option A – Google Colab:** open `notebook/2802494723_analysis.ipynb` in Colab (File → Open notebook → GitHub tab → paste the repository URL) and choose *Runtime → Run all*. The first cell creates the folder structure and downloads the dataset from UCI automatically.

**Option B – Local:**
```bash
git clone https://github.com/farrelardan456-pixel/uas-Rahadian-Farrel-Ardan-2802494723-birmingham-parking.git
cd uas-Rahadian-Farrel-Ardan-2802494723-birmingham-parking
pip install -r requirements.txt
cd notebook
jupyter notebook 2802494723_analysis.ipynb   # then Kernel → Restart & Run All
```
All paths are relative (`../data/raw/dataset.csv`) and the random seed is fixed (`RANDOM_STATE = 42`).

## Use of AI tools
I used an AI assistant (Kiro / Claude) to help write and debug the Python code, suggest suitable models and charts, build the HTML dashboard template, and edit the English of the text. Example prompts: "Help me build a time-based train/test split and compare a seasonal-naive baseline with gradient boosting for car-park occupancy"; "How can I simulate redirecting drivers from full car parks to car parks with spare space?". I checked every result against the notebook output, re-ran the notebook from top to bottom, and chose the dataset and the business case myself, asked for a redesign of the dashboard and changes to the forecast setup, compared the reported numbers with the notebook output, and uploaded and organised the repository myself. I also used GitHub Copilot only to move the uploaded files into the required folder structure. All numbers in this repository are produced by the notebook from the real UCI data.
