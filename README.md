<p align="center">
  <a href="https://portfolio-puce-psi-16.vercel.app/"><img src="assets/arcade/identity.jpg" width="100%" alt="Khuzaima Ruknuddin | Computer vision and web development | Open to internships"></a>
</p>

<p align="center">
  <a href="https://portfolio-puce-psi-16.vercel.app/"><img src="assets/arcade/portfolio.svg" width="32%" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/khuzaimah-ruknuddin-0968512a4"><img src="assets/arcade/linkedin.svg" width="32%" alt="LinkedIn"></a>
  <a href="mailto:krgraphics07@gmail.com"><img src="assets/arcade/mail.svg" width="32%" alt="Email me"></a>
</p>

I’m **Khuzaima Ruknuddin**. I build computer vision tools and web apps. Two questions have kept me busy lately. How do you count a car that reverses over the same line? What happens when two people book the same bike?

I’m in my final year of Computer Science (AI & ML) at **Anjuman Institute of Technology and Management, Bhatkal**. I graduate in 2027 and I’m looking for a **backend or applied AI internship** in Bengaluru or remotely.

<h2><img src="assets/arcade/focus.svg" width="100%" alt="Featured builds"></h2>

<p align="center">
  <a href="https://ruknuddin07.github.io/intelligent-traffic-monitoring/"><img src="assets/neon/flowlens.jpg" width="49%" alt="Open FlowLens traffic monitor"></a>
  <a href="https://ruknuddin07.github.io/car-bike-rental/"><img src="assets/neon/roadbook.jpg" width="49%" alt="Open Roadbook rental demo"></a>
</p>

### [FlowLens](https://github.com/Ruknuddin07/intelligent-traffic-monitoring) · Traffic monitoring

**One car, eight positions, one count.** I give the counting line a little room on either side so a shaky detection won’t trigger it. Once a car crosses, I remember its track ID, even if it reverses.

<p align="center">
  <a href="https://ruknuddin07.github.io/intelligent-traffic-monitoring/"><img src="assets/pulse/crossings.svg" width="100%" alt="The seventh position clears the band. The eighth reverses direction and the total stays at one."></a>
</p>

[Run the monitor](https://ruknuddin07.github.io/intelligent-traffic-monitoring/) · [Analytics](https://ruknuddin07.github.io/intelligent-traffic-monitoring/#analytics) · [Tracking logic](https://github.com/Ruknuddin07/intelligent-traffic-monitoring/blob/main/docs/engine.js#L4-L44) · [OpenCV code](https://github.com/Ruknuddin07/intelligent-traffic-monitoring/blob/main/app.py)

<details>
<summary><strong>Replay the test frame by frame</strong></summary>

The [test](https://github.com/Ruknuddin07/intelligent-traffic-monitoring/blob/main/test_monitor.cjs#L17-L21) moves one track every 80 milliseconds. In the image, larger values are farther down the screen.

| Sample | Position | What the tracker sees |
| --- | --- | --- |
| 1 | 80 | Starts above the line |
| 2–4 | 89, 92, 91 | Inside the buffer from 87 to 93 |
| 5–6 | 86, 90 | Moves up and returns to the buffer |
| **7** | **95** | Clears the buffer and counts once |
| 8 | 85 | Reverses with the same track ID |

In the [browser demo](https://ruknuddin07.github.io/intelligent-traffic-monitoring/), choose **Change source → Run test clip** to see two tracks cross in opposite directions. The demo detects motion, so a moving shadow can still fool it.

</details>

### [Roadbook](https://github.com/Ruknuddin07/car-bike-rental) · Car and bike rentals

**Can the next rider pick up the bike on my return date?** Yes. I reserve each day up to the return date in SQLite. If two bookings overlap by even one day, the second booking rolls back.

<p align="center">
  <a href="https://ruknuddin07.github.io/car-bike-rental/"><img src="assets/pulse/slots.svg" width="100%" alt="A three-day booking blocks overlapping dates and leaves the return date available to the next rider."></a>
</p>

[Rent a vehicle](https://ruknuddin07.github.io/car-bike-rental/) · [Dashboard](https://ruknuddin07.github.io/car-bike-rental/#dashboard) · [Payment history](https://ruknuddin07.github.io/car-bike-rental/#payments) · [Reservation code](https://github.com/Ruknuddin07/car-bike-rental/blob/main/reservations.py#L93-L108)

<details>
<summary><strong>Try a refund or inspect the two-account test</strong></summary>

In the [demo](https://ruknuddin07.github.io/car-bike-rental/), book the Classic 350 for three days and cancel before pickup. The payment and refund both stay in the history, and the balance returns to ₹0. The demo runs in your browser and simulates payments.

In the Flask app, the combination of city, vehicle and date must be unique. I use [two renter accounts](https://github.com/Ruknuddin07/car-bike-rental/blob/main/test_reservations.py#L50-L63) to check what happens when the second person tries to book the same bike in Bengaluru.

| Second renter’s request | Result |
| --- | --- |
| Overlap by a day | Rejected with no partial booking |
| Pick up on the return date | Accepted |
| Cancel the first renter’s booking | Rejected |
| Book the original dates after the first renter cancels | Accepted |

</details>

<h2><img src="assets/arcade/more.svg" width="100%" alt="More projects"></h2>

<p align="center">
  <a href="https://ruknuddin07.github.io/BLACKOUT-NOVA/"><img src="assets/arcade/blackout.svg" width="49%" alt="Play BLACKOUT"></a>
  <a href="https://ruknuddin07.github.io/ai-resume-job-matcher/"><img src="assets/arcade/matcher.svg" width="49%" alt="Try the résumé and job matcher"></a>
</p>

<p align="center">
  <a href="https://ruknuddin07.github.io/student-performance-prediction/"><img src="assets/arcade/scores.svg" width="49%" alt="Explore student score predictions"></a>
  <a href="https://ruknuddin07.github.io/fake-news-detection/"><img src="assets/arcade/headlines.svg" width="49%" alt="Try the headline classifier"></a>
</p>

For **[BLACKOUT](https://github.com/Ruknuddin07/BLACKOUT-NOVA)**, I helped plan a campus mystery for 14 teams at NOVA. We gave the teams half a torn banknote. To finish, they had to find the person carrying the matching half.

- **[Résumé matcher](https://github.com/Ruknuddin07/ai-resume-job-matcher)** · See why [Data Intern ranks first](https://ruknuddin07.github.io/ai-resume-job-matcher/) for the sample résumé, then change a skill and compare the ranking.
- **[Student scores](https://github.com/Ruknuddin07/student-performance-prediction)** · [Compare ridge regression with a simple average](https://ruknuddin07.github.io/student-performance-prediction/) on 60 synthetic examples held out for testing.
- **[Headline classifier](https://github.com/Ruknuddin07/fake-news-detection)** · [Inspect the mistakes](https://ruknuddin07.github.io/fake-news-detection/) a logistic regression model makes on a small dataset. It learns wording patterns and can’t verify a news story.

<h2><img src="assets/arcade/gear.svg" width="100%" alt="My toolkit"></h2>

<p align="center">
  <img src="assets/pulse/stack.svg" width="100%" alt="Python, JavaScript, SQL, HTML, CSS, OpenCV, NumPy, scikit-learn, PyMuPDF, Flask, SQLAlchemy, SQLite, Git, GitHub, VS Code and Canva">
</p>

Away from code, I design posters for college events. If you’re hiring an intern or want to talk about a project, [email me](mailto:krgraphics07@gmail.com).

**[Portfolio](https://portfolio-puce-psi-16.vercel.app/)** · [LinkedIn](https://www.linkedin.com/in/khuzaimah-ruknuddin-0968512a4) · [All repositories](https://github.com/Ruknuddin07?tab=repositories) · [GitHub activity](https://github.com/Ruknuddin07#js-contribution-activity-description)
