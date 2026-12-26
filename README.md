<p align="center"><a href="https://portfolio-puce-psi-16.vercel.app/"><img src="assets/shore/intro.svg" alt="Khuzaima Ruknuddin | Computer vision and web development. Final-year AI &amp; ML student in Bhatkal, open to internships." width="100%" align="top"></a><a href="#projects"><img src="assets/shore/work.svg" alt="View projects" width="35%" align="top"></a><a href="https://portfolio-puce-psi-16.vercel.app/cv.pdf"><img src="assets/shore/cv.svg" alt="Download CV" width="32%" align="top"></a><a href="https://portfolio-puce-psi-16.vercel.app/"><img src="assets/shore/portfolio.svg" alt="Portfolio" width="33%" align="top"></a><a href="mailto:krgraphics07@gmail.com?subject=Question%20about%20your%20projects"><img src="assets/shore/ask.svg" alt="Ask me about a project" width="25%" align="top"></a><a href="https://github.com/Ruknuddin07?tab=repositories"><img src="assets/shore/github.svg" alt="GitHub repositories" width="25%" align="top"></a><a href="https://www.linkedin.com/in/khuzaimah-ruknuddin-0968512a4"><img src="assets/shore/linkedin.svg" alt="LinkedIn" width="25%" align="top"></a><a href="mailto:krgraphics07@gmail.com"><img src="assets/shore/email.svg" alt="Email me" width="25%" align="top"></a><a href="https://portfolio-puce-psi-16.vercel.app/"><img src="assets/shore/sunset.jpg" alt="Bhatkal, India at sunset. Visit my portfolio." width="100%" align="top"></a></p>

<details>
<summary><strong>See Bhatkal in the rain</strong></summary>

<a href="https://portfolio-puce-psi-16.vercel.app/"><img src="assets/shore/rain.jpg" alt="Bhatkal in the rain, with a lighthouse across the bay" width="100%" align="top"></a>

</details>

I’m **Khuzaima Ruknuddin**, a final-year Computer Science student specialising in AI & ML at **Anjuman Institute of Technology and Management, Bhatkal**. I graduate in 2027 and I’m looking for a software development or applied AI internship in **Bengaluru** or **remotely**.

<a name="projects"></a>

<img src="assets/shore/projects.svg" width="100%" alt="Selected projects">

<p align="center"><a href="https://ruknuddin07.github.io/intelligent-traffic-monitoring/"><img src="assets/shore/flowlens.jpg" alt="FlowLens · Open the traffic monitor" width="49%" align="top"></a> <a href="https://ruknuddin07.github.io/car-bike-rental/"><img src="assets/shore/roadbook.jpg" alt="Roadbook · Try a rental booking" width="49%" align="top"></a></p>

### [FlowLens](https://github.com/Ruknuddin07/intelligent-traffic-monitoring) · Computer vision

I wanted to count a car once, even if it stopped on the line and reversed. The tracker gives each vehicle an ID and remembers which IDs have crossed. A narrow buffer around the line keeps small movements from triggering a count.

[Run the monitor](https://ruknuddin07.github.io/intelligent-traffic-monitoring/) · [Analytics](https://ruknuddin07.github.io/intelligent-traffic-monitoring/#analytics) · [Tracking logic](https://github.com/Ruknuddin07/intelligent-traffic-monitoring/blob/main/docs/engine.js#L4-L44) · [OpenCV code](https://github.com/Ruknuddin07/intelligent-traffic-monitoring/blob/main/app.py)

<details>
<summary><strong>Replay the test frame by frame</strong></summary>

<a href="https://ruknuddin07.github.io/intelligent-traffic-monitoring/"><img src="assets/shore/crossings.svg" alt="One vehicle clears the counting line on sample seven and reverses on sample eight." width="100%" align="top"></a>

The [test](https://github.com/Ruknuddin07/intelligent-traffic-monitoring/blob/main/test_monitor.cjs#L17-L21) moves one track every 80 milliseconds. Larger positions are farther down the video frame.

| Sample | Position | What the tracker sees |
| --- | --- | --- |
| 1 | 80 | Starts above the line |
| 2–4 | 89, 92, 91 | Inside the buffer from 87 to 93 |
| 5–6 | 86, 90 | Moves up and returns to the buffer |
| **7** | **95** | Clears the buffer and counts once |
| 8 | 85 | Reverses with the same track ID |

In the [browser demo](https://ruknuddin07.github.io/intelligent-traffic-monitoring/), choose **Change source → Run test clip** to see two tracks cross in opposite directions. The demo detects motion, so a moving shadow can still fool it.
</details>

### [Roadbook](https://github.com/Ruknuddin07/car-bike-rental) · Web development

Can someone pick up a bike on the day I return it? In Roadbook, yes. I reserve each rental day in SQLite and leave the return date free. If a single day overlaps with another booking, the whole request rolls back.

[Rent a vehicle](https://ruknuddin07.github.io/car-bike-rental/) · [Dashboard](https://ruknuddin07.github.io/car-bike-rental/#dashboard) · [Payment history](https://ruknuddin07.github.io/car-bike-rental/#payments) · [Reservation code](https://github.com/Ruknuddin07/car-bike-rental/blob/main/reservations.py#L93-L108)

<details>
<summary><strong>Try a refund or inspect the two-account test</strong></summary>

<a href="https://ruknuddin07.github.io/car-bike-rental/"><img src="assets/shore/slots.svg" alt="Three reserved days. A second rider can pick up the bike on the return date." width="100%" align="top"></a>

In the [demo](https://ruknuddin07.github.io/car-bike-rental/), book the Classic 350 for three days and cancel before pickup. The payment and refund both stay in the history, and the balance returns to ₹0. The demo runs in your browser and simulates payments.

In the Flask app, the combination of city, vehicle and date must be unique. I use [two renter accounts](https://github.com/Ruknuddin07/car-bike-rental/blob/main/test_reservations.py#L50-L63) to check what happens when the second person tries to book the same bike in Bengaluru.

| Second renter’s request | Result |
| --- | --- |
| Overlap by a day | Rejected with no partial booking |
| Pick up on the return date | Accepted |
| Cancel the first renter’s booking | Rejected |
| Book the original dates after the first renter cancels | Accepted |
</details>

<img src="assets/shore/lab.svg" width="100%" alt="More projects">

**[BLACKOUT](https://github.com/Ruknuddin07/BLACKOUT-NOVA)** · I helped plan a campus mystery for 14 teams at NOVA. Each team had half a torn banknote and had to find the person carrying the other half. [Play the demo](https://ruknuddin07.github.io/BLACKOUT-NOVA/)

**[Résumé matcher](https://github.com/Ruknuddin07/ai-resume-job-matcher)** · Change a skill in the sample résumé and see how it affects the job rankings. [Compare roles](https://ruknuddin07.github.io/ai-resume-job-matcher/)

**[Student scores](<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1160 222" width="1160" height="222" role="img">
<title>Roadbook · A three-day booking, a rejected overlap and an accepted booking on the return date.</title>
<style>
text{font-family:Consolas,'Liberation Mono',monospace}
.title{font-family:Arial,Helvetica,sans-serif;font-weight:900;font-style:italic;letter-spacing:-1px}
.tag{letter-spacing:2px;font-weight:700}
@keyframes light{0%,100%{opacity:.45}50%{opacity:1}}
@keyframes crawl{to{stroke-dashoffset:-120}}
@media (prefers-reduced-motion:no-preference){
.light{animation:light 3s ease-in-out infinite}
.crawl{animation:crawl 6s linear infinite}

}
</style>
<defs>
<pattern id="grid" width="34" height="34" patternUnits="userSpaceOnUse"><path d="M34 0H0V34" fill="none" stroke="#ff8059" opacity=".1"/></pattern>
<radialGradient id="haze" cx="80%" cy="42%" r="70%"><stop stop-color="#ff8059" stop-opacity=".13"/><stop offset="1" stop-color="#ff8059" stop-opacity="0"/></radialGradient>
<pattern id="stripe" width="12" height="12" patternUnits="userSpaceOnUse" patternTransform="rotate(32)"><rect width="4" height="12" fill="#ff8059" opacity=".6"/></pattern>
</defs>
<path d="M0 0H1138L1160 22V222H22L0 200Z" fill="#090c17"/>
<rect x="12" y="12" width="1136" height="198" fill="url(#haze)"/>
<rect x="12" y="12" width="1136" height="198" fill="url(#grid)"/>
<path d="M1 28V1H1137L1159 23V221H23L1 199Z" stroke="#ff8059" stroke-opacity=".45" stroke-width="2" fill="none"/>
<text x="32" y="46" font-size="37" fill="#ff8059" class="title" >ROADBOOK</text><text x="33" y="81" font-size="22" fill="#9caec7" class="tag" >BENGALURU</text><text x="29" y="149" font-size="68" fill="#F2F8FF" class="title" >03</text><text x="143" y="145" font-size="27" fill="#F2F8FF" class="tag" >DAYS</text><text x="33" y="193" font-size="22" fill="#ff8059" class="" >CLASSIC 350</text><path d="M352 23V198" stroke="#463549" stroke-width="2" fill="none" /><text x="436" y="41" font-size="23" fill="#9caec7" class="" text-anchor="middle">D0</text><path d="M380 53v144" stroke="#ff8059" stroke-width="1" fill="none" opacity=".28"/><text x="549" y="41" font-size="23" fill="#9caec7" class="" text-anchor="middle">D1</text><path d="M493 53v144" stroke="#ff8059" stroke-width="1" fill="none" opacity=".28"/><text x="662" y="41" font-size="23" fill="#9caec7" class="" text-anchor="middle">D2</text><path d="M606 53v144" stroke="#ff8059" stroke-width="1" fill="none" opacity=".28"/><text x="775" y="41" font-size="23" fill="#9caec7" class="" text-anchor="middle">D3</text><path d="M719 53v144" stroke="#ff8059" stroke-width="1" fill="none" opacity=".28"/><text x="888" y="41" font-size="23" fill="#9caec7" class="" text-anchor="middle">D4</text><path d="M832 53v144" stroke="#ff8059" stroke-width="1" fill="none" opacity=".28"/><rect x="495" y="57" width="335" height="37" fill="#94dfff" rx="5"/><text x="520" y="83" font-size="22" fill="#090c17" class="tag" >A  /  RESERVED</text><text x="974" y="84" font-size="22" fill="#94dfff" class="tag" >BOOKED</text><rect x="382" y="109" width="221" height="37" fill="#6b392f" rx="5" stroke="#ff8059" stroke-width="2"/><rect x="495" y="110" width="106" height="35" fill="url(#stripe)" /><text x="400" y="135" font-size="23" fill="#F2F8FF" class="tag" >B</text><path d="M535 116l23 23m0-23-23 23" stroke="#F2F8FF" stroke-width="4" fill="none" /><path d="M616 128H946" stroke="#ff8059" stroke-width="2" fill="none" stroke-dasharray="5 10" class="crawl"/><text x="974" y="136" font-size="22" fill="#ff8059" class="tag" >CONFLICT</text><rect x="834" y="161" width="108" height="37" fill="#62ffc0" rx="5"/><text x="851" y="188" font-size="23" fill="#090c17" class="tag" >B</text><path d="M891 180l8 8 17-19" stroke="#090c17" stroke-width="4" fill="none" /><text x="974" y="188" font-size="22" fill="#62ffc0" class="tag" >ACCEPTED</text><path d="M832 45V155" stroke="#ffda88" stroke-width="2" fill="none" stroke-dasharray="5 5"/><path d="M823 48l9 10 9-10" stroke="#ffda88" stroke-width="3" fill="none" />
</svg>
)** · Does ridge regression beat a simple average? I compared both on 60 held-out examples from a synthetic dataset. [See the results](https://ruknuddin07.github.io/student-performance-prediction/)

**[Headline classifier](https://github.com/Ruknuddin07/fake-news-detection)** · Explore the wording patterns a logistic regression model picks up and where it goes wrong. It can’t verify a news story. [Inspect predictions](https://ruknuddin07.github.io/fake-news-detection/)

## What I work with

- **Computer vision and ML** · Python, OpenCV, NumPy, scikit-learn
- **Web development** · JavaScript, HTML, CSS, Flask, SQL, SQLAlchemy, SQLite
- **Tools and design** · Git, GitHub, VS Code, PyMuPDF, Canva

I also design posters for college events. If you’d like to talk about a project or an internship, [email me at krgraphics07@gmail.com](mailto:krgraphics07@gmail.com).

[Portfolio](https://portfolio-puce-psi-16.vercel.app/) · [CV](https://portfolio-puce-psi-16.vercel.app/cv.pdf) · [LinkedIn](https://www.linkedin.com/in/khuzaimah-ruknuddin-0968512a4) · [All repositories](https://github.com/Ruknuddin07?tab=repositories) · [GitHub activity](https://github.com/Ruknuddin07#js-contribution-activity-description)
