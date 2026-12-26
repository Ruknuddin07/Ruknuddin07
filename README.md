<a href="https://portfolio-puce-psi-16.vercel.app/"><img width="100%" src="assets/tide/bhatkal.jpg" alt="Khuzaima Ruknuddin · Computer vision and web development · Bhatkal, India · Open to internships"></a>

<p align="center">
  <strong><a href="https://portfolio-puce-psi-16.vercel.app/">Portfolio</a> &nbsp; · &nbsp; <a href="https://portfolio-puce-psi-16.vercel.app/cv.pdf">View CV</a> &nbsp; · &nbsp; <a href="https://www.linkedin.com/in/khuzaimah-ruknuddin-0968512a4">LinkedIn</a> &nbsp; · &nbsp; <a href="mailto:krgraphics07@gmail.com">Email</a></strong>
</p>

I’m **Khuzaima**, a final-year Computer Science (AI & ML) student at Anjuman Institute of Technology and Management in Bhatkal. I graduate in 2027. I’m looking for a **software development or applied AI internship**, either in Bengaluru or remotely.

## Featured projects

<p align="center">
  <a href="https://ruknuddin07.github.io/intelligent-traffic-monitoring/"><img src="assets/shore/flowlens.jpg" width="49%" alt="Try FlowLens, a traffic monitor"></a>
  <a href="https://ruknuddin07.github.io/car-bike-rental/"><img src="assets/shore/roadbook.jpg" width="49%" alt="Try Roadbook, a car and bike rental app"></a>
</p>

**[FlowLens](https://github.com/Ruknuddin07/intelligent-traffic-monitoring)** tracks vehicles in video and counts crossings in each direction. I used track IDs to count a car only once, even when it reverses. [Try the monitor ↗](https://ruknuddin07.github.io/intelligent-traffic-monitoring/)

**[Roadbook](https://github.com/Ruknuddin07/car-bike-rental)** lets people book cars and bikes. I used SQLite to prevent overlapping rentals while keeping the return date available for the next rider. [Try a booking ↗](https://ruknuddin07.github.io/car-bike-rental/)

<details>
<summary><strong>How I tested both projects</strong></summary>

#### One vehicle, eight positions

<img src="assets/shore/crossings.svg" width="100%" alt="The seventh sample clears the buffer. The car reverses at sample eight and the count stays at one.">

In my [tracking test](https://github.com/Ruknuddin07/intelligent-traffic-monitoring/blob/main/test_monitor.cjs#L17-L21), a car moves near the line for six frames. On the seventh it clears the buffer. On the eighth it comes back with the same ID, so the count stays at one.

[Tracking code](https://github.com/Ruknuddin07/intelligent-traffic-monitoring/blob/main/docs/engine.js#L4-L44) · [OpenCV version](https://github.com/Ruknuddin07/intelligent-traffic-monitoring/blob/main/app.py) · [Analytics](https://ruknuddin07.github.io/intelligent-traffic-monitoring/#analytics)

#### Two renters, one bike

<img src="assets/shore/slots.svg" width="100%" alt="A rental overlapping by one day fails. A rental starting on the return date succeeds.">

I [tested two renter accounts](https://github.com/Ruknuddin07/car-bike-rental/blob/main/test_reservations.py#L50-L63) against the same bike. Each rental day has a unique combination of city, vehicle and date. If one day is taken, SQLite rolls back the whole booking.

The browser demo simulates payments. Try cancelling a booking before pickup to see the charge and refund in the payment history.

[Reservation code](https://github.com/Ruknuddin07/car-bike-rental/blob/main/reservations.py#L93-L108) · [Dashboard](https://ruknuddin07.github.io/car-bike-rental/#dashboard) · [Payment history](https://ruknuddin07.github.io/car-bike-rental/#payments)

</details>

## More projects

- **[Résumé matcher](https://github.com/Ruknuddin07/ai-resume-job-matcher)** · [Change the skills](https://ruknuddin07.github.io/ai-resume-job-matcher/) in a sample résumé and see how three internships move up or down the ranking.
- **[Student scores](https://github.com/Ruknuddin07/student-performance-prediction)** · [Compare ridge regression](https://ruknuddin07.github.io/student-performance-prediction/) with a simple average on 60 held-out synthetic examples.
- **[Headline classifier](https://github.com/Ruknuddin07/fake-news-detection)** · [Inspect the mistakes](https://ruknuddin07.github.io/fake-news-detection/) a model makes when it relies on wording alone.
- **[BLACKOUT](https://github.com/Ruknuddin07/BLACKOUT-NOVA)** · I helped plan a campus mystery for 14 teams at NOVA. The final clue was half a torn banknote. [Play the demo](https://ruknuddin07.github.io/BLACKOUT-NOVA/)

## Tools I use

**Vision & ML** &nbsp; Python, OpenCV, NumPy, scikit-learn  
**Web & data** &nbsp; JavaScript, HTML, CSS, Flask, SQL, SQLite, SQLAlchemy  
**Design** &nbsp; Canva for college event posters

<details>
<summary>Bhatkal after dark</summary>

<a href="https://portfolio-puce-psi-16.vercel.app/"><img src="assets/shore/rain.jpg" width="100%" alt="A lighthouse across the bay in the rain. Visit my portfolio."></a>

</details>

[krgraphics07@gmail.com](mailto:krgraphics07@gmail.com) · [All repositories](https://github.com/Ruknuddin07?tab=repositories)
