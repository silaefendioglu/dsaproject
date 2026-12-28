# My Life Through My Camera Roll

**DSA 210 – Introduction to Data Science · Term Project · Sıla Efendioğlu**

> What do my photo habits say about my daily life?

## Key results

| | Question | Answer | Evidence |
|---|---|---|---|
| **H1** | Do I take more photos when I travel? | **Yes, on trips abroad:** about **14× more** photos per day (median 41.5 vs 3). **Not** on trips in Türkiye. | Mann-Whitney p ≈ 4 × 10⁻²⁵, permutation test p < 0.001, **12 of 12** trips above a normal day |
| **H2** | Did I start taking photos later in the day? | **No.** My photo hours did change, but in the **other direction**: days with a night photo went down from 45% (prep year) to 26% (2nd year). | Chi-square p ≈ 0.0006, Cramér's V = 0.16 (small effect) |
| **H3** | Can my photo habits show special days? | **Partly.** A random forest finds special days much better than simple baselines (F1 0.46 vs 0.26). It finds **78%** of trip days, but only **1 of 11** holidays. | Permutation test p ≈ 0.01 |

**Other findings**
- Only about **half** of my photo library was taken by me. The rest are screenshots, WhatsApp images and photos from friends.
- GPS is missing for almost all of my own photos, but not for my friends' photos: the missing values depend on the device.
- With my **new phone** (Nov 2024) I take *fewer* photos on normal days, but my big days became much bigger.
- A busy photo day is not always a special day: sometimes it is **one moment photographed many times** (burst mode, many tries for a LinkedIn photo).

### Key figures

**The biggest peaks in my photo history are trips** (orange: abroad, green: in Türkiye)
![Photos per week over time](figures/eda_2_timeline.png)

**H1 · Every one of my 12 trips abroad is far above a normal day**
![Median photos per day for each trip](figures/h1_trips.png)

**H2 · Night photos became less common, not more**
![Share of photo days with a night photo, by school year](figures/h2_night_by_year.png)

**H3 · The model finds trips abroad easily, but holidays look like normal days**
![Share of special days found by the model, by type](figures/h3_recall_by_type.png)

All other figures are in the [`figures`](figures) folder and in the notebooks.

## 1. Motivation

My phone keeps a record of my life. Every photo has a date, a time, a time zone and sometimes a location. I did not download a ready dataset. Instead, I used the information from my own photos as my dataset.

I want to understand the **rhythm** of my life. By rhythm, I mean three things:
- **how many** photos I take,
- **what time of day** I take them,
- **where** I am when I take them.

The project follows the three main steps of data science: **explore, infer, predict**.

| | Topic | Question | Step |
|---|---|---|---|
| EDA | — | How many photos do I take, when, and what kind (photo, video, screenshot)? | Explore |
| H1 | **Where?** | Do I take more photos on days when I am travelling? | Infer |
| H2 | **When?** | Did I start taking photos later in the day over the years? | Infer |
| H3 | **Which day?** | Can my photo habits show if a day was a special day, like a birthday, a concert or a holiday? | Predict |

I study the period **September 2023 – December 2026**. I split this period into school years and summer breaks. A school year starts at the end of September and ends in June. The summer break is between them (July – September):

| School year | Dates (about) | For me |
|---|---|---|
| 2023–24 | end of Sep 2023 – Jun 2024 | Prep year |
| 2024–25 | end of Sep 2024 – Jun 2025 | 1st year |
| 2025–26 | end of Sep 2025 – Jun 2026 | 2nd year |
| 2026–27 | end of Sep 2026 – Dec 2026 | 3rd year (not finished yet) |

The exact start and end dates will come from the Sabancı University academic calendar.

## 2. Data

| | Details |
|---|---|
| **Source** | The photo library on my iPhone (also on my Mac with iCloud Photos) |
| **How I collected it** | I ran a read-only SQL query on the Photos database on my Mac. It only takes the **information about each photo**, not the photos themselves. |
| **Size** | 75,580 items (65,511 photos and 10,069 videos), from 2017 to 2026 |
| **Study period** | September 2023 – December 2026 · 44,422 items |
| **Columns** | date and time, time zone, GPS location (rounded), type (photo / video / screenshot / live photo), favorite or not, size, video length, camera model |

**Problems in the data (I will fix them in the EDA step)**
- About 90% of the items have no GPS location. I will look at the reason in the EDA step. Because of this, I use the **time zone** to find my travel days. This is also better for my privacy.
- A few items have impossible dates (for example 1979). I will remove them.
- Some items come from other devices (cameras, iPads) or are saved images. I will find them with the camera model column.

### Privacy
The raw data stays **only on my computer**. It is not uploaded to GitHub (it is in `.gitignore`). This repository only has a **daily summary table**: no GPS locations, no file names, only daily counts and similar numbers. Hidden and deleted photos were not included in the data.

## 3. Hypotheses

**H1 · Travel** – I take more photos on days when I am travelling.
- H₀: The number of photos per day is the same on travel days and on normal days.
- Hₐ: The number of photos per day is higher on travel days.

**H2 · Time of day** – Over the years, I started taking photos later in the day.
- H₀: The time of day of my photos does not depend on the school year.
- Hₐ: It depends on the school year, and later school years have more night photos.
- I compare only the school-year periods. Summer breaks are shown separately, because daily life in summer is very different.

**H3 · Special days** – A model can guess if a day was a special day (for example a birthday, a concert, a holiday or a trip) by only looking at my photos from that day. It can do this better than a very simple model.
- H₀: The model is not better than a simple baseline model. My photo habits do not carry information about special days.
- Hₐ: The model is better than the simple baseline model (higher F1 score).
- I will make the list of special days myself. This list does not come from the photo data.

## 4. Methods (from the DSA 210 course)

| Step | Methods |
|---|---|
| Cleaning and EDA | daily summary table, missing data (MCAR / MAR / MNAR), median and IQR, boxplots, z-scores, histograms with log scale |
| H1 | Mann-Whitney U test, permutation test |
| H2 | Chi-square test (night photo yes/no × school year, counted on **days**), Kruskal-Wallis test, KDE and KL divergence |
| H3 | Logistic regression, k-NN, decision tree, random forest, compared with a simple baseline model; train/test split, cross-validation, confusion matrix, precision / recall / F1; permutation test (shuffle the special-day labels) |
| Extra | k-means clustering to find "types of days", with the elbow method and silhouette score |
| Discussion | other factors that can affect the results (for example travel or a new phone), shown in a causal diagram. My data is not from an experiment, so I do not claim cause and effect. |

**Note on data leakage:** In H1, I find travel days with the time zone. Trips are also special days in H3, so I do **not** give the time zone to the models in H3. Otherwise the model would already know the answer.

## 5. Folder structure (plan)

```
├── data/
│   └── daily_photos.csv        # daily summary table, no private information
├── notebooks/
│   ├── 01_cleaning.ipynb
│   ├── 02_eda.ipynb
│   ├── 03_hypothesis_tests.ipynb
│   └── 04_prediction.ipynb
├── figures/
├── report/                     # final presentation (PDF)
└── README.md
```

## 6. Timeline

| Date | What I will do |
|---|---|
| 15 Dec | Collect the data, write the idea and hypotheses (done) |
| 16 – 18 Dec | Clean the data, remove private information, make the daily table, make my list of special days (done) |
| 19 – 22 Dec | Explore the data (EDA) (done) |
| 22 Dec | Hypothesis tests (H1, H2) (done) |
| 24 Dec | Prediction models (H3) and clustering (done) |
| 26 – 28 Dec | Final charts and presentation |
| 30 Dec | Final check, make the repository public |
