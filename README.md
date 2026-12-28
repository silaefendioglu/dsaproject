# My Life Through My Camera Roll

**DSA 210 – Introduction to Data Science · Term Project · Sıla Efendioğlu**

> What do my photo habits say about my daily life?

**Presentation (10 slides):** [report/presentation.pdf](report/presentation.pdf)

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

The exact dates come from the Sabancı University academic calendar (see [`data/school_calendar.csv`](data/school_calendar.csv)).

## 2. Data

| | Details |
|---|---|
| **Source** | The photo library on my iPhone (also on my Mac with iCloud Photos) |
| **How I collected it** | I ran a read-only SQL query on the Photos database on my Mac. It only takes the **information about each photo**, not the photos themselves. |
| **Size** | 75,580 items (65,511 photos and 10,069 videos), from 2017 to 2026 |
| **Study period** | September 2023 – December 2026 · 44,424 items, of which **22,677** were taken with my own devices |
| **Columns** | date and time, time zone, GPS location (rounded), type (photo / video / screenshot / live photo), favorite or not, size, video length, camera model |

**Problems in the data and how I handled them** (details in [`01_cleaning.ipynb`](notebooks/01_cleaning.ipynb))
- **Not everything was taken by me.** Using the camera model, I split the items into: my own devices, screenshots, photos from friends' cameras, and items without a camera model (mostly saved WhatsApp/Instagram media). I only count **my own** items.
- **GPS is missing** for about 90% of the items. It is not random: my own phones almost never saved a location, but my friends' phones did. So I do not use GPS. I use the **time zone** to find my trips abroad instead. It found 12 trips, and I checked that all 12 are real. This is also better for my privacy.
- A few items had **impossible dates** (for example 1979). I removed everything before 2017.
- **Times** are stored in UTC. I converted them to the local time of the place where the photo was taken.

### Special days
For H3 I made a list of my special days **from memory**: trips abroad and in Türkiye, my birthday, concerts, a wedding, a graduation ceremony, New Year's Eve and religious holidays (118 days in total). Friends' birthdays are "uncertain" (we do not always celebrate on the day), so I left them out of the model.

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

**H3 · Special days** – A model can guess if a day was a special day (for example a birthday, a concert, a holiday or a trip) by only looking at my photo habits on that day and the days around it. It can do this better than a very simple model.
- H₀: The model is not better than a simple baseline model. My photo habits do not carry information about special days.
- Hₐ: The model is better than the simple baseline model (higher F1 score).
- I made the list of special days myself (see *Special days* above). It does not come from the photo data.

## 4. Methods (from the DSA 210 course)

| Step | Methods |
|---|---|
| Cleaning and EDA | daily summary table, missing data (MCAR / MAR / MNAR), median and IQR, boxplots, z-scores, histograms with log scale |
| H1 | Mann-Whitney U test, permutation test (10,000 shuffles); checks: sign test on whole trips, each phone separately, Welch t-test on log scale |
| H2 | Chi-square test (night photo yes/no × school year, counted on **days**, because photos come in bursts), Cramér's V, Kruskal-Wallis test, KL divergence |
| H3 | Logistic regression, k-NN, decision tree, random forest, compared with two baselines (majority class, busy-day rule); **grouped** 5-fold cross-validation (all days of a month stay together); precision / recall / F1, PR-AUC, confusion matrix; permutation test (shuffle the special-day labels) |
| Extra | k-means clustering to find "types of days", with the elbow method and silhouette score; PCA to show the groups in 2D |
| Discussion | confounders that can affect the results (for example the new phone or trips). My data is not from an experiment, so I do not claim cause and effect. |

**Notes on data leakage (H3)**
- I find trips with the time zone, so the models do **not** see the time zone. Otherwise they would already know the answer.
- Days of the same trip are very similar. With a random split, day 3 of a trip could be in training and day 4 in testing. So all days of a month stay together in the same fold.
- I did not change any special-day labels after looking at the photo counts or the model's errors.

## 5. Limitations

- **One person, observational data.** The results describe my habits. They show differences, not causes.
- **The new phone is a confounder.** I switched phones in November 2024, in the middle of the study. This can explain part of the changes between school years (H2).
- **Labels from memory.** Some special days are surely missing from my list (for example, a trip to Antalya in September 2023 that I could not date exactly).
- **Some of my own videos** have no camera model in the database, so they are not counted as "mine".
- **The 3rd school year** has only a few months of data so far.

## 6. Folder structure

```
├── data/
│   ├── daily_photos.csv          # daily summary table, no private information
│   └── school_calendar.csv       # Sabancı University academic calendar
├── notebooks/
│   ├── 01_cleaning.ipynb         # raw export → daily table
│   ├── 02_eda.ipynb              # exploratory data analysis
│   ├── 03_hypothesis_tests.ipynb # H1 and H2
│   └── 04_prediction.ipynb       # H3 and day types (k-means)
├── figures/                      # all charts
├── report/                       # final presentation (PDF)
└── README.md
```

**How to run:** Python 3 with `pandas`, `numpy`, `scipy`, `scikit-learn` and `matplotlib`. Notebooks 02–04 run from `data/daily_photos.csv`. Notebook 01 needs the raw export, which stays private.

## 7. Timeline

| Date | Step |
|---|---|
| 15 Dec | Collect the data, write the idea and hypotheses |
| 16 – 18 Dec | Clean the data, remove private information, make the daily table, make my list of special days |
| 19 – 22 Dec | Explore the data (EDA) |
| 22 Dec | Hypothesis tests (H1, H2) |
| 24 Dec | Prediction models (H3) and clustering |
| 28 Dec | Final README and presentation |
| 30 Dec | Final check and making the repository public |
