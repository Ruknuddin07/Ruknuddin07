<a href="https://portfolio-puce-psi-16.vercel.app/"><img src="assets/console/identity.jpg" width="100%" alt="Khuzaima Ruknuddin · Computer vision and web development · Bhatkal, India · Open to internships · Visit my portfolio"></a>

<p align="center">
  <a href="https://www.linkedin.com/in/khuzaimah-ruknuddin-0968512a4"><img src="assets/console/linkedin.svg" width="49%" alt="Connect with me on LinkedIn"></a>
  <a href="mailto:krgraphics07@gmail.com"><img src="assets/console/email.svg" width="49%" alt="Email Khuzaima"></a>
</p>

<p align="center"><strong><a href="https://portfolio-puce-psi-16.vercel.app/">Portfolio</a> &nbsp; · &nbsp; <a href="https://portfolio-puce-psi-16.vercel.app/cv.pdf">View CV</a> &nbsp; · &nbsp; <a href="#selected-projects">Projects</a></strong></p>

### <code>whoami</code>

I’m **Khuzaima Ruknuddin**, a final-year Computer Science student specialising in AI & ML at Anjuman Institute of Technology and Management, Bhatkal. I graduate in 2027.

- I build **computer vision tools** and **web apps**. Two problems I’ve worked on are counting a car just once when it reverses and keeping two people from booking the same bike.
- I also design posters for college events and helped plan **BLACKOUT**, a campus mystery for 14 teams.
- I’m looking for a **software development or applied AI internship** in Bengaluru or with a remote team.

### Tech stack

<img width="100%" src="assets/console/tools.svg" alt="Languages and markup — Python, JavaScript, HTML, CSS. Vision and machine learning — OpenCV, NumPy, scikit-learn. Web and tools — Flask, SQLite, Git and Canva.">

### GitHub activity

<a href="https://github.com/Ruknuddin07#js-contribution-activity-description"><img width="100%" src="assets/console/december.svg" alt="December 1–26, 2026 snapshot. 54 contributions across 7 days, including a five-day streak. Open my current GitHub calendar."></a>

### Featured build

<a href="https://ruknuddin07.github.io/intelligent-traffic-monitoring/"><img width="100%" src="assets/console/flowlens.svg" alt="Open FlowLens, a traffic monitor that counts vehicles crossing a line in either direction."></a>

**[FlowLens](https://github.com/Ruknuddin07/intelligent-traffic-monitoring)** tracks movement across a line in a video. I wanted to know whether a car backing up would throw off the count. I gave each track an ID so the counter can recognise a vehicle it has already counted.

**[Try the monitor](https://ruknuddin07.github.io/intelligent-traffic-monitoring/)** and choose **Change source → Run test clip**. You should see one crossing in each direction. [View analytics](https://ruknuddin07.github.io/intelligent-traffic-monitoring/#analytics) · [OpenCV code](https://github.com/Ruknuddin07/intelligent-traffic-monitoring/blob/main/app.py)

<details>
<summary>How I tested the counter in eight frames</summary>

<img src="assets/shore/crossings.svg" width="100%" alt="At frame seven the car clears the buffer. At frame eight it reverses, and the count stays at one.">

In the [tracking test](https://github.com/Ruknuddin07/intelligent-traffic-monitoring/blob/main/test_monitor.cjs#L17-L21), a car moves near the line for six frames. It clears the buffer on frame seven and comes back on frame eight. The [tracker](https://github.com/Ruknuddin07/intelligent-traffic-monitoring/blob/main/docs/engine.js#L4-L44) keeps the same ID, so the count stays at one.

</details>

### Selected projects

<p align="center">
  <a href="https://ruknuddin07.github.io/car-bike-rental/"><img width="49%" src="assets/console/roadbook.svg" alt="Try Roadbook. A bike booked through the 14th is available on the 15th."></a>
  <a href="https://ruknuddin07.github.io/BLACKOUT-NOVA/"><img width="49%" src="assets/console/blackout.svg" alt="Play BLACKOUT. I helped plan the matching banknote clue at NOVA."></a>
</p>

| Project | What to try | Stack |
| :--- | :--- | :--- |
| [**Roadbook**](https://github.com/Ruknuddin07/car-bike-rental) | [Book a bike](https://ruknuddin07.github.io/car-bike-rental/), cancel before pickup and check the simulated refund in [payment history](https://ruknuddin07.github.io/car-bike-rental/#payments). | Flask, SQLite |
| [**BLACKOUT**](https://github.com/Ruknuddin07/BLACKOUT-NOVA) | [Run a round](https://ruknuddin07.github.io/BLACKOUT-NOVA/) with two teams and watch the scoreboard change as they play. | JavaScript |
| [**Résumé matcher**](https://github.com/Ruknuddin07/ai-resume-job-matcher) | [Edit a sample résumé](https://ruknuddin07.github.io/ai-resume-job-matcher/) and see how the ranking of three internships changes. | Python, TF-IDF |
| [**Student scores**](https://github.com/Ruknuddin07/student-performance-prediction) | [Compare predictions](https://ruknuddin07.github.io/student-performance-prediction/) from ridge regression and a simple average on 60 synthetic test records. | Python, scikit-learn |
| [**Headline classifier**](https://github.com/Ruknuddin07/fake-news-detection) | [Inspect misclassified headlines](https://ruknuddin07.github.io/fake-news-detection/) to see where a model relying on wording alone goes wrong. | Python, TF-IDF |

<details>
<summary>Inside Roadbook · Two renters, one bike</summary>

<img src="assets/shore/slots.svg" width="100%" alt="An overlapping reservation fails. A second rental starting on the return date succeeds.">

I [tested two renter accounts](https://github.com/Ruknuddin07/car-bike-rental/blob/main/test_reservations.py#L50-L63) against the same bike. Each rental day has a unique combination of city, vehicle and date. If one day is taken, [SQLite rolls back the whole booking](https://github.com/Ruknuddin07/car-bike-rental/blob/main/reservations.py#L93-L108). A second rider can still pick up the bike on the first rider’s return date.

[Booking dashboard](https://ruknuddin07.github.io/car-bike-rental/#dashboard) · [Payment history](https://ruknuddin07.github.io/car-bike-rental/#payments)

</details>

### Questions I’m exploring

- **Computer vision** — How can I keep the same vehicle ID when two cars briefly overlap?
- **Machine learning** — Which words cause the headline classifier to make a confident mistake?

### Get in touch

If your team is working on video analysis or booking systems, I’d love to hear about a problem you’re solving.

[krgraphics07@gmail.com](mailto:krgraphics07@gmail.com) · [LinkedIn](https://www.linkedin.com/in/khuzaimah-ruknuddin-0968512a4) · [Portfolio](https://portfolio-puce-psi-16.vercel.app/) · [CV](https://portfolio-puce-psi-16.vercel.app/cv.pdf) · [All repositories](https://github.com/Ruknuddin07?tab=repositories)
