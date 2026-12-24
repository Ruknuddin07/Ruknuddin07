<p align="center"><img src="assets/neon/identity.jpg" width="100%" alt="Khuzaima Ruknuddin | AI, machine learning and software development"></p>

<p align="center">
  <a href="https://www.linkedin.com/in/khuzaimah-ruknuddin-0968512a4"><img src="assets/neon/connect.svg" width="32%" alt="Connect on LinkedIn"></a>
  <a href="mailto:krgraphics07@gmail.com"><img src="assets/pulse/email.svg" width="32%" alt="Email Khuzaima"></a>
  <a href="https://portfolio-puce-psi-16.vercel.app/"><img src="assets/pulse/portfolio.svg" width="32%" alt="Visit my portfolio"></a>
</p>

<p align="center"><img src="assets/pulse/signal.svg" width="100%" alt="Open to internships in Bengaluru or remotely"></p>

I’m **Khuzaima Ruknuddin**, a final-year Computer Science student specialising in AI and Machine Learning at **Anjuman Institute of Technology and Management, Bhatkal**. I graduate in 2027.

I build computer vision tools and web apps, mostly in Python and JavaScript. I also design posters for college events. I’m looking for an internship in **backend development or applied AI**.

<img src="assets/neon/featured.svg" width="100%" alt="01 / Featured projects">

<p align="center">
  <a href="https://ruknuddin07.github.io/intelligent-traffic-monitoring/"><img src="assets/neon/flowlens.jpg" width="49%" alt="Launch FlowLens"></a>
  <a href="https://ruknuddin07.github.io/car-bike-rental/"><img src="assets/neon/roadbook.jpg" width="49%" alt="Launch Roadbook"></a>
</p>

### [FlowLens](https://github.com/Ruknuddin07/intelligent-traffic-monitoring) · Traffic monitoring

A vehicle crosses the line and backs up. In this [test](https://github.com/Ruknuddin07/intelligent-traffic-monitoring/blob/main/test_monitor.cjs#L17-L21), I want to count it **once**. The yellow dot marks the crossing.

<a href="https://ruknuddin07.github.io/intelligent-traffic-monitoring/"><img src="assets/pulse/crossings.svg" width="100%" alt="FlowLens test. Eight positions, one crossing at sample seven. Open the monitor."></a>

[Live monitor](https://ruknuddin07.github.io/intelligent-traffic-monitoring/) · [Analytics](https://ruknuddin07.github.io/intelligent-traffic-monitoring/#analytics) · [Tracker](https://github.com/Ruknuddin07/intelligent-traffic-monitoring/blob/main/docs/engine.js#L4-L44) · [OpenCV](https://github.com/Ruknuddin07/intelligent-traffic-monitoring/blob/main/app.py)

<details>
<summary><strong>Why the seventh dot counts</strong></summary>

The [test](https://github.com/Ruknuddin07/intelligent-traffic-monitoring/blob/main/test_monitor.cjs#L17-L21) feeds the tracker a position every 80 milliseconds. In image coordinates, larger numbers are lower down.

| Sample | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Vertical position | 80 | 89 | 92 | 91 | 86 | 90 | **95** | 85 |

The line is at 90. Positions from 87 through 93 are inside the shaded band. Sample seven clears the band, so I mark that track ID as counted. Sample eight comes back up with the same ID. The total stays at one.

To see two tracks, choose **Change source → Run test clip**. You should get one crossing in each direction. The browser version detects motion, so a moving shadow can still fool it.

</details>

### [Roadbook](https://github.com/Ruknuddin07/car-bike-rental) · Car and bike rentals

If I book a bike for three days, someone else should be able to pick it up on my return date. A day earlier and we’ve got a problem.

<a href="https://ruknuddin07.github.io/car-bike-rental/"><img src="assets/pulse/slots.svg" width="100%" alt="Bengaluru booking test. Renter A reserves three days. Renter B can book on the return date, but overlapping dates are rejected."></a>

[Book a ride](https://ruknuddin07.github.io/car-bike-rental/) · [Dashboard](https://ruknuddin07.github.io/car-bike-rental/#dashboard) · [Payments](https://ruknuddin07.github.io/car-bike-rental/#payments) · [Code](https://github.com/Ruknuddin07/car-bike-rental/blob/main/reservations.py#L93-L108)

<details>
<summary><strong>What I check with two renter accounts</strong></summary>

In the Flask app, I reserve a row in SQLite for each rental day. The city, vehicle and date together have to be unique. If even one day is taken, the entire booking rolls back.

The [booking test](https://github.com/Ruknuddin07/car-bike-rental/blob/main/test_reservations.py#L50-L63) starts with a three-day rental in Bengaluru. Here’s what happens when the second renter tries the same bike.

| Second request | Result |
| --- | --- |
| Overlap by one day | Rejected. No partial booking. |
| Pick up on the first renter’s return date | Accepted. |
| Cancel the first renter’s booking | Rejected. Only the owner can cancel. |
| Book the original dates after the owner cancels | Accepted. |

The public demo runs in one browser and simulates payments. Try renting the Classic 350 for three days, then cancel before pickup. The payment and refund both stay in the history, and the balance goes back to ₹0.

</details>

<img src="assets/neon/lab.svg" width="100%" alt="02 / More projects">

<p align="center">
  <a href="https://ruknuddin07.github.io/BLACKOUT-NOVA/"><img src="assets/pulse/blackout.svg" width="49%" alt="BLACKOUT · Open demo"></a>
  <a href="https://ruknuddin07.github.io/ai-pdf-document-assistant/"><img src="assets/pulse/pdf.svg" width="49%" alt="PDF search · Open demo"></a>
</p>

<p align="center">
  <a href="https://ruknuddin07.github.io/movie-recommendation-system/"><img src="assets/pulse/movies.svg" width="49%" alt="Movie recommendations · Open demo"></a>
  <a href="https://ruknuddin07.github.io/ai-resume-job-matcher/"><img src="assets/pulse/match.svg" width="49%" alt="Résumé matcher · Open demo"></a>
</p>

<p align="center">
  <a href="https://ruknuddin07.github.io/student-performance-prediction/"><img src="assets/pulse/scores.svg" width="49%" alt="Student scores · Open demo"></a>
  <a href="https://ruknuddin07.github.io/fake-news-detection/"><img src="assets/pulse/news.svg" width="49%" alt="Headline classifier · Open demo"></a>
</p>

For **[BLACKOUT](https://github.com/Ruknuddin07/BLACKOUT-NOVA)**, I helped plan a campus mystery for 14 teams at NOVA. One clue was half a torn banknote. Teams had to find the person carrying the matching half.

<details>
<summary><strong>Open the source code and sample questions</strong></summary>

| Demo | A question to try | Code |
| --- | --- | --- |
| [PDF search](https://ruknuddin07.github.io/ai-pdf-document-assistant/) | How long can I borrow lab equipment? Check the answer on page 2. | [PyMuPDF](https://github.com/Ruknuddin07/ai-pdf-document-assistant) |
| [Movie recommendations](https://ruknuddin07.github.io/movie-recommendation-system/) | Why does *Station Echo* come up first for *Orbit Rescue*? | [Ranking](https://github.com/Ruknuddin07/movie-recommendation-system) |
| [Résumé matcher](https://ruknuddin07.github.io/ai-resume-job-matcher/) | Which skills did the matcher find in the sample résumé? | [Text matching](https://github.com/Ruknuddin07/ai-resume-job-matcher) |
| [Student scores](https://ruknuddin07.github.io/student-performance-prediction/) | Does regression beat the average on this synthetic data? | [Model](https://github.com/Ruknuddin07/student-performance-prediction) |
| [Headline classifier](https://ruknuddin07.github.io/fake-news-detection/) | Which examples did the classifier get wrong? | [Evaluation](https://github.com/Ruknuddin07/fake-news-detection) |
| [BLACKOUT](https://ruknuddin07.github.io/BLACKOUT-NOVA/) | Can you repeat the five flashes on the first try? | [Game](https://github.com/Ruknuddin07/BLACKOUT-NOVA) |

</details>

<img src="assets/neon/tools.svg" width="100%" alt="03 / Toolkit">

<p align="center"><img src="assets/pulse/stack.svg" width="100%" alt="Python, JavaScript, SQL, HTML, CSS, OpenCV, NumPy, scikit-learn, PyMuPDF, Flask, SQLAlchemy, SQLite, Git, GitHub, VS Code and Canva"></p>

**[krgraphics07@gmail.com](mailto:krgraphics07@gmail.com)** · [LinkedIn](https://www.linkedin.com/in/khuzaimah-ruknuddin-0968512a4) · [Repositories](https://github.com/Ruknuddin07?tab=repositories) · [Activity](https://github.com/Ruknuddin07#js-contribution-activity-description)
