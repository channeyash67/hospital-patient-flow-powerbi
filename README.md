# Hospital Service Efficiency Dashboard

An interactive Microsoft Power BI dashboard analyzing patient wait times, department flow, and care quality across **1,000 patient records (Jan–Jun 2026)** across **6 departments**, shifts, and urgency tiers against a **<20-minute** triage-to-consultation target.

## Key Metrics (Jan–Jun 2026)
- **Total Patients:** 1,000 (1K)
- **Average Wait Time:** 24 minutes (target: <20 min)
- **Patients Waiting >30 Min:** 288 (28.8% of total)
- **Average Patient Satisfaction:** 4.30 / 5.0 (based on 1,000 surveys; goal: 4.5+)

## Key Insights
- **Longest Department Waits:** Neurology leads at 31 mins, followed by Cardiology (28), Orthopedics (24), Pediatrics (24), General Medicine (21), and Dermatology (18).
- **Shift Congestion:** Morning handles the highest volume at 520 patients with a 26-min average wait, compared to Afternoon (402 patients, 22 mins) and Evening (78 patients, 17 mins).
- **Wait-Time Bands:** 474 patients (47.4%) waited 15–30 mins, 252 (25.2%) waited 30–45 mins, 232 (23.2%) waited under 15 mins, and 42 (4.2%) waited over 45 mins.
- **Department Volume Leaders:** General Medicine (297, 29.7%), Orthopedics (169, 16.9%), and Pediatrics (166, 16.6%) drive the largest share of visits.
- **Physician Load:** Top recorded volumes include Dr. Gupta (84), Dr. Menon (82), Dr. Joshi (80), Dr. Patil (75), Dr. Bansal (73), and Dr. Khan (72).

## Tools & Features
- **Microsoft Power BI** (interactive slicers for Month, Department, and Shift; KPI cards; bar, donut, and combo visuals)
- **DAX & Data Modeling** (wait-time thresholds, shift/department aggregations, satisfaction tracking)

## Dashboard Preview
![Hospital Service Efficiency Dashboard](Screenshots/hospital.png)

## Repository Contents
- `Screenshots/hospital.png` – Dashboard preview screenshot
- Power BI project/report file (`.pbix` or `.pbip`)
```[cite: 2, 4]

Also double-check two tiny visual polish items on `hospital.jpg` if you ever re-export it: `Normal 25 (46...)` is slightly truncated on the donut label, and `Neurolo... 91 (9.1%)` clips slightly at the top-left.

When you're ready for Step 2, create the empty GitHub repository and share whether you want to verify your local Git setup first.