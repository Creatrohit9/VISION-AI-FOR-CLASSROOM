# ClassVision AI – classroom face-recognition attendance + academic records in Power BI

A Flask app for college teachers (SDG 4 · Quality Education). The classroom camera recognises
students who opted in, logs attendance automatically, links each student to their academic record,
and feeds everything to the teacher's **Power BI Desktop** so they can spot who may need support early.

![dashboard](screenshots/dashboard.png)

## What it does
| Page | Purpose |
|---|---|
| **Live camera** | Webcam/USB camera in the browser; a frame every 2–10 s is analysed and students are marked present live |
| **Classroom photo** | Upload a photo / CCTV frame → annotated faces + attendance |
| `camera_agent.py` | Headless agent for a classroom PC with a CCTV / IP (RTSP) camera |
| **Students / Enroll** | Consent-based enrollment: ID, name, class, link to an academic record, 3–10 face photos |
| **Academic records** | 4,424 real college student records (UCI, CC BY 4.0) |
| **Sessions** | Roster per lecture with teacher overrides (manual marks are labelled) |
| **Dashboard** | Attendance trend, attendance band vs. grade, students who may need support |
| **Power BI** | Live CSV feeds + ZIP export, Power Query (M), DAX measures, report layout |
| **Privacy** | Consent, withdrawal, no video storage, local processing |

## AI / image processing
* **Default (no downloads):** OpenCV Haar-cascade face detector → face refinement → LBPH recogniser with a
  distance threshold **and** a best-vs-second-best margin, so people who are not enrolled stay "Unknown".
* **Optional deep models:** drop YuNet + SFace ONNX files in `models/` (see `models/README.md`) and the app
  switches to them automatically – recommended for large lecture halls.
* Measured on the demo (36 enrolled + 4 non-consenting people, 24 lectures × 3 frames, `demo/accuracy.txt`):
  97.8 % of faces detected, 87.3 % of enrolled faces named per frame with **0 named as the wrong student**,
  **96.2 % of attendances captured per lecture**, 2 false "present" marks out of 741.
  These are clean frontal faces; real classrooms are harder, so validate with your own class first.

## Run it
```bash
# Windows: double-click run.bat     macOS/Linux: ./run.sh
pip install -r requirements.txt
python demo/build_demo.py     # optional: builds the demo class (about 1 minute)
python app.py                 # open http://127.0.0.1:5000
```
Environment variables: `CV_API_KEY` (protects /api/*), `CV_SECRET_KEY`, `CV_HOST`, `CV_PORT`,
`CV_LBPH_THRESHOLD` (75), `CV_LBPH_MARGIN` (5).

Classroom CCTV: `python camera_agent.py --source rtsp://... --class "Informatics Eng. - Year 1" --title "Lecture 25"`

## Power BI Desktop
1. Keep the app running (or download **Power BI › Download all as ZIP**; `powerbi/sample-data/` has a ready copy).
2. Paste the queries from `powerbi/power-query.m` (Transform data › Blank Query › Advanced Editor).
3. Add relationships and the measures/columns from `powerbi/dax-measures.dax`.
4. Build the 3 pages described in `powerbi/dashboard-layout.md` (Class overview, Student drill-through, Class vs. college cohort).

Feeds: `/api/powerbi/Students.csv`, `AcademicRecords.csv`, `Sessions.csv`, `Attendance.csv`, `Frames.csv`, `export.zip`.

## Data – read this
* **Academic records are real** but anonymised: UCI “Predict Students’ Dropout and Academic Success”
  (Realinho et al., 2022, CC BY 4.0) – see `data/README.md`. There is no public dataset that pairs real
  students' faces with their grades, and using one would be unlawful, so faces and records are joined
  only through the app's consent-based enrollment.
* **Demo faces** are the anonymous Olivetti/ORL research faces, randomly paired with records – see `demo/README.md`.
* **Demo attendance is simulated** (presence is random; recognition is real). Don't read demo charts as findings.

## Privacy (summary – full text on the Privacy page)
Opt-in only, written consent recorded per student, one-click deletion of face data, no video stored,
everything runs locally, the teacher can override every mark, and "needs support" means *check in*, not sanction.
Face data is biometric personal data under India's DPDP Act 2023 and GDPR Art. 9: get your institution's
approval before using it with real students.
