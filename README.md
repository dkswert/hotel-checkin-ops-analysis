# hotel-checkin-ops-analysis
# Hotel Check-In Bottleneck & Upsell Analysis

*Disclaimer: Built using a synthetic dataset (1,015 raw rows → 1,000 cleaned bookings) to model self-service hotel check-in operations, data cleaning, and upsell economics.*

## Executive Summary
* **Queue & Labor Savings:** Shifting 60% of peak afternoon Front Desk check-ins (`15:00–18:00`, avg `358.0s`) to automated channels (`66.6s` avg) saves **~10.68 front-desk hours** per 30-day sample.
* **Operational Friction:** Late-night (`22:00–03:00`) Kiosk ID-scan retries spike to **14.3%**, flagging a clear UX/lighting check for unattended overnight arrivals.
* **Upsell Revenue:** Automated channels convert significantly higher than rushed desk lines (`$9.47`/check-in on Mobile and `$6.11` on Kiosk vs. `$1.68` on Front Desk).

## Data Cleaning Audit
| Check | Before | After | Action Taken |
| :--- | :--- | :--- | :--- |
| **Total rows** | `1,015` | `1,000` | Dropped `15` duplicate `booking_id` exports |
| **Channel strings** | `11` variants | `3` channels | Standardized casing/whitespace (`Front Desk`, `Kiosk`, `Mobile`) |
| **Duration outliers** | `9` invalid/stuck | Quarantined | Flagged `<= 0s` and `> 1800s` rows as `NaN` so averages aren't skewed |
| **Missing revenue** | `10` `NaN`s | `0` `NaN`s | Filled `0.0` only where `upsell_accepted == False` |

## Charts
![Average Check-In Duration by Hour](chart_1_checkin_by_hour.png)
![ID-Scan Retry Rate by Hour](chart_2_retry_by_hour.png)
![Total Upsell Revenue by Channel](chart_3_upsell_revenue.png)

## Repository Files
* `hotel_checkin_ops_analysis.ipynb` — Full Colab/Jupyter notebook (cleaning audit, metrics, and plotting code).
* `synthetic_hotel_checkins_raw.csv` — Raw synthetic dataset with intentional data-quality bugs for reproducibility.
* `chart_1_checkin_by_hour.png`, `chart_2_retry_by_hour.png`, `chart_3_upsell_revenue.png` — Exported visuals.
