<a href="https://portfolio-studio-seven-ashy.vercel.app/"><img src="assets/runline/cover.jpg" alt="Khuzaima Ruknuddin · Computer vision and web development · Bhatkal, India · Open to internships" width="100%"></a>

<p align="center">
  <a href="https://portfolio-studio-seven-ashy.vercel.app/"><img src="assets/runline/portfolio.svg" alt="Visit my portfolio" width="24%"></a>
  <a href="https://portfolio-studio-seven-ashy.vercel.app/cv.pdf"><img src="assets/runline/cv.svg" alt="View my CV" width="24%"></a>
  <a href="https://www.linkedin.com/in/khuzaimah-ruknuddin-0968512a4"><img src="assets/runline/social.svg" alt="LinkedIn" width="24%"></a>
  <a href="mailto:krgraphics07@gmail.com"><img src="assets/runline/email.svg" alt="Email Khuzaima" width="24%"></a>
</p>

I’m **Khuzaima Ruknuddin**, a final-year Computer Science (AI & ML) student at Anjuman Institute of Technology and Management, Bhatkal. I graduate in 2027. I build web apps and computer vision tools, and I design posters for college events.

I’m looking for a **software development or applied AI internship** in Bengaluru or with a remote team.

## Six projects to try

<a href="https://ruknuddin07.github.io/intelligent-traffic-monitoring/"><img src="assets/runline/flowlens.jpg" alt="01 · FlowLens — Traffic monitoring with OpenCV and JavaScript. Try the monitor." width="100%"></a>

**[FlowLens](https://ruknuddin07.github.io/intelligent-traffic-monitoring/)** tracks vehicles crossing a line in either direction. Choose **Change source → Run test clip** to see one crossing each way. I used track IDs to avoid counting a vehicle twice when it backs up.

[Live monitor](https://ruknuddin07.github.io/intelligent-traffic-monitoring/) · [Analytics](https://ruknuddin07.github.io/intelligent-traffic-monitoring/#analytics) · [Source code](https://github.com/Ruknuddin07/intelligent-traffic-monitoring)

<a href="https://ruknuddin07.github.io/car-bike-rental/"><img src="assets/runline/roadbook.jpg" alt="02 · Roadbook — Car and bike rentals with Flask and SQLite. Try a booking." width="100%"></a>

**[Roadbook](https://ruknuddin07.github.io/car-bike-rental/)** handles car and bike bookings without overlapping rentals. Book a bike for three days, cancel from the [dashboard](https://ruknuddin07.github.io/car-bike-rental/#dashboard) before pickup and look for the simulated refund in your payment history.

[Try a booking](https://ruknuddin07.github.io/car-bike-rental/) · [Payments](https://ruknuddin07.github.io/car-bike-rental/#payments) · [Source code](https://github.com/Ruknuddin07/car-bike-rental)

<a href="https://ruknuddin07.github.io/BLACKOUT-NOVA/"><img src="assets/runline/blackout.jpg" alt="03 · BLACKOUT — A shared-screen campus game in JavaScript. Play a round." width="100%"></a>

**[BLACKOUT](https://ruknuddin07.github.io/BLACKOUT-NOVA/)** is a shared-screen game for up to 14 teams. I helped plan the campus mystery for NOVA at AITM. In the final round, teams had to find the person carrying the other half of a torn banknote.

[Play a round](https://ruknuddin07.github.io/BLACKOUT-NOVA/) · [Source code](https://github.com/Ruknuddin07/BLACKOUT-NOVA)

<a href="https://ruknuddin07.github.io/ai-resume-job-matcher/"><img src="assets/runline/matcher.jpg" alt="04 · Résumé Matcher — Compare a skills summary with three internships using TF-IDF." width="100%"></a>

**[Résumé Matcher](https://ruknuddin07.github.io/ai-resume-job-matcher/)** ranks three sample internships by how closely their descriptions match a skills summary. Swap Python and SQL for HTML and CSS to see which role moves up.

[Compare skills](https://ruknuddin07.github.io/ai-resume-job-matcher/) · [Source code](https://github.com/Ruknuddin07/ai-resume-job-matcher)

<a href="https://ruknuddin07.github.io/student-performance-prediction/"><img src="assets/runline/scores.jpg" alt="05 · Student Scores — Explore a ridge regression model with synthetic data." width="100%"></a>

**[Student Scores](https://ruknuddin07.github.io/student-performance-prediction/)** estimates a score from weekly study hours, attendance and a previous result. Move one slider at a time, then check the model’s average error on 60 synthetic test records.

[Try the estimator](https://ruknuddin07.github.io/student-performance-prediction/) · [Source code](https://github.com/Ruknuddin07/student-performance-prediction)

<a href="https://ruknuddin07.github.io/fake-news-detection/"><img src="assets/runline/headlines.jpg" alt="06 · Headline Check — Explore how a logistic regression classifier responds to wording." width="100%"></a>

**[Headline Check](https://ruknuddin07.github.io/fake-news-detection/)** shows how much a single word can change a prediction. Rewrite a headline while keeping its meaning and watch the scores shift. The model learned from just 24 examples and can’t verify facts.

[Test a headline](https://ruknuddin07.github.io/fake-news-detection/) · [Source code](https://github.com/Ruknuddin07/fake-news-detection)

## Behind the projects

<details>
<summary><strong>FlowLens</strong> · What happens when a car reverses?</summary>

<img src="assets/shore/crossings.svg" width="100%" alt="The count reaches one at frame seven and stays there at frame eight.">

In my [eight-frame test](https://github.com/Ruknuddin07/intelligent-traffic-monitoring/blob/main/test_monitor.cjs#L17-L21), the car stays near the line for six frames. It clears the buffer on frame seven and reverses on frame eight. The [tracker](https://github.com/Ruknuddin07/intelligent-traffic-monitoring/blob/main/docs/engine.js#L4-L44) keeps the same ID, so the count stays at one.

</details>

<details>
<summary><strong>Roadbook</strong> · Can two people reserve the same bike?</summary>

<img src="assets/shore/slots.svg" width="100%" alt="An overlapping booking fails. A rental starting on the return date succeeds.">

I [tested two accounts](https://github.com/Ruknuddin07/car-bike-rental/blob/main/test_reservations.py#L50-L63) against the same bike. Each rental day has a unique combination of city, vehicle and date. If one day is taken, [SQLite rolls back the booking](https://github.com/Ruknuddin07/car-bike-rental/blob/main/reservations.py#L93-L108). A second rider can pick up the bike on the return date.

</details>

**Vision & machine learning** &nbsp; Python · OpenCV · NumPy · scikit-learn  
**Web & data** &nbsp; JavaScript · HTML · CSS · Flask · SQLAlchemy · SQLite  
**Development & design** &nbsp; Git · GitHub · Canva

[All repositories](https://github.com/Ruknuddin07?tab=repositories) · [Live GitHub activity](https://github.com/Ruknuddin07#js-contribution-activity-description)

---

**Get in touch** &nbsp; [krgraphics07@gmail.com](mailto:krgraphics07@gmail.com) · [LinkedIn](https://www.linkedin.com/in/khuzaimah-ruknuddin-0968512a4) · [Portfolio](https://portfolio-studio-seven-ashy.vercel.app/) · [CV](https://portfolio-studio-seven-ashy.vercel.app/cv.pdf)
