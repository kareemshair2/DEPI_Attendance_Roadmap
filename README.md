# DEPI · Public-Service Appointment Attendance

Group-level analysis of synthetic appointment records — a DEPI **AI & Data Science — Data Scientist** portfolio project.

**Live site:** https://kareemshair2.github.io/DEPI_Attendance_Roadmap/

## What is in this repository

| File | Purpose |
| --- | --- |
| `index.html` | Responsive, dependency-free project site: portfolio layout, KPI cards, charts, section navigation |
| `DEPI_Attendance_Roadmap.png` | 2560 × 1440 presentation slide, ready for PowerPoint / Slides / Keynote |
| `assets/fonts/` | Alexandria and Arslan Wessam typefaces (served locally, no external font requests) |

## Project at a glance

- **1,000 → 903** synthetic appointment records after cleaning (97 rows excluded)
- **83.2%** attendance rate — `attended ÷ (attended + no-show)`, denominator **790**
- **113** cancelled / rescheduled visits reported separately, never counted as missed
- Compared by **lead time**, **time of day** and **appointment type**, with 95% margin of error and small-group flags (n < 30)
- Deliverables: analysis tables, 3 charts, recommendation note, 4-page Streamlit dashboard, acceptance checks

## Site sections

Overview · Dataset · Data Cleaning · Methodology · Key Findings · Recommendations · Outcomes · Limitations · Future Improvements

## Source material

The site summarises `project2_attendance.ipynb`, `appointments_synthetic.csv`, the artefacts in `outputs/` and `app.py` from the original project. The UI/UX redesign did not change any analytical result, calculation or recorded finding.

## Run locally

Open `index.html` in a modern browser, or serve the folder:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Design notes

DEPI palette — blue `#014976`, orange `#FBAE42`, paper `#F4F3EF`. Local fonts, CSS variables only, no framework or external dependencies. Responsive from mobile to wide desktop, with reduced-motion support and a simple mobile menu.
