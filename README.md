<a href="https://github.com/Ruknuddin07/intelligent-traffic-monitoring/blob/main/test_monitor.cjs#L17-L21">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/fieldnotes/track-dark.svg">
    <img width="100%" src="assets/fieldnotes/track-light.svg" alt="Khuzaima Ruknuddin, Bhatkal, India. A FlowLens test plots eight positions and counts one crossing. Open the test.">
  </picture>
</a>

I’m **Khuzaima Ruknuddin**, a final-year Computer Science student at Anjuman Institute of Technology and Management in Bhatkal. I specialise in AI and machine learning. Most of my code here is Python and JavaScript.

I’m looking for a **backend or computer vision internship** in Bengaluru or remotely. I graduate in 2027.

[Email me](mailto:krgraphics07@gmail.com) · [LinkedIn](https://www.linkedin.com/in/khuzaimah-ruknuddin-0968512a4) · [All repositories](https://github.com/Ruknuddin07?tab=repositories)

## Two problems I’ve been working on

### [FlowLens](https://github.com/Ruknuddin07/intelligent-traffic-monitoring) · Counting traffic

The chart up top comes from a test I wrote for FlowLens. One vehicle moves back and forth across a line. The orange dot marks the only crossing I want to count.

I left a narrow buffer around the line. When a track makes it all the way across, I mark its ID as counted. The browser version detects motion, so even a moving shadow can fool it.

[Open the monitor](https://ruknuddin07.github.io/intelligent-traffic-monitoring/) · [Read the tracker](https://github.com/Ruknuddin07/intelligent-traffic-monitoring/blob/main/docs/engine.js#L4-L44) · [OpenCV version](https://github.com/Ruknuddin07/intelligent-traffic-monitoring/blob/main/app.py)

<details>
<summary>Why the seventh dot counts</summary>

The [test](https://github.com/Ruknuddin07/intelligent-traffic-monitoring/blob/main/test_monitor.cjs#L17-L21) feeds the tracker a position every 80 milliseconds. In image coordinates, larger numbers are lower down.

| Sample | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Vertical position | 80 | 89 | 92 | 91 | 86 | 90 | **95** | 85 |

The line is at 90. Positions from 87 through 93 are inside the shaded band. Sample seven is the first one below the band. Sample eight comes back up with the same ID, so the total stays at one.

To see two different tracks, open the demo and choose **Change source → Run test clip**. You should get one crossing in each direction.

</details>

### [Roadbook](https://github.com/Ruknuddin07/car-bike-rental) · Car and bike rentals

If I book a bike for three days, someone else should be able to pick it up on my return date. A day earlier and we’ve got a problem.

In the Flask app, I reserve a row in SQLite for each rental day. The city, vehicle and date together have to be unique. If even one day is taken, the entire booking rolls back.

[Try a booking](https://ruknuddin07.github.io/car-bike-rental/) · [Payment history](https://ruknuddin07.github.io/car-bike-rental/#payments) · [Reservation code](https://github.com/Ruknuddin07/car-bike-rental/blob/main/reservations.py#L93-L108)

<details>
<summary>What I check with two renter accounts</summary>

The [booking test](https://github.com/Ruknuddin07/car-bike-rental/blob/main/test_reservations.py#L50-L63) starts with a three-day rental in Bengaluru. Here’s what happens when the second renter tries the same bike.

| Second request | Result |
| --- | --- |
| Overlap by one day | Rejected. No partial booking. |
| Pick up on the first renter’s return date | Accepted. |
| Cancel the first renter’s booking | Rejected. Only the owner can cancel. |
| Book the original dates after the owner cancels | Accepted. |

The public demo runs in one browser and simulates payments. Try renting the Classic 350 for three days, then cancel before pickup. The payment and refund both stay in the history, and the balance goes back to ₹0.

</details>

## Around campus

I design posters for college events. For **[BLACKOUT](https://github.com/Ruknuddin07/BLACKOUT-NOVA)**, I also helped plan a campus mystery for 14 teams. One clue was half a torn banknote. Teams had to find the person carrying the matching half.

[Play the browser game](https://ruknuddin07.github.io/BLACKOUT-NOVA/)

## Smaller projects

| Demo | A question to try | Code |
| --- | --- | --- |
| [PDF search](https://ruknuddin07.github.io/ai-pdf-document-assistant/) | How long can I borrow lab equipment? Check the answer on page 2. | [PyMuPDF](https://github.com/Ruknuddin07/ai-pdf-document-assistant) |
| [Movie recommendations](https://ruknuddin07.github.io/movie-recommendation-system/) | Why does *Station Echo* come up first for *Orbit Rescue*? | [Ranking](https://github.com/Ruknuddin07/movie-recommendation-system) |
| [Résumé matcher](https://ruknuddin07.github.io/ai-resume-job-matcher/) | Which skills did the matcher find in the sample résumé? | [Text matching](https://github.com/Ruknuddin07/ai-resume-job-matcher) |
| [Student scores](https://ruknuddin07.github.io/student-performance-prediction/) | Does regression beat the average on this synthetic data? | [Model](https://github.com/Ruknuddin07/student-performance-prediction) |
| [Headline classifier](https://ruknuddin07.github.io/fake-news-detection/) | Which examples did the classifier get wrong? | [Evaluation](https://github.com/Ruknuddin07/fake-news-detection) |

**Tools I use** · Python, OpenCV, NumPy, scikit-learn, Flask, SQLAlchemy, SQLite, JavaScript, HTML, CSS, Git and Canva.
