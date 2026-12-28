# Hi, I'm Dimitri Samaha

I'm interested in quantitative finance and applied probability: forecasting, Monte Carlo methods and systematic trading. I like questions where the honest answer comes from careful out of sample testing, a proof, or a clean simulation, and I write the code to check my own claims.

Python is my main language (NumPy, pandas, SciPy, Matplotlib), and I also build full applications with Django, Flask, FastAPI and pygame.

## Research

**[Volatility forecasting](https://github.com/Dimitri-Samaha/volatility-forecasting)**
Walk forward forecasting of daily volatility on 9 US assets over 20 years: historical volatility, EWMA, GARCH(1,1) and HAR against ridge regression and gradient boosting, scored with QLIKE and MSE and compared with Diebold Mariano tests. Variance is never observed, so I compare range based and overnight gap based targets with the squared return. Findings: EWMA is a hard baseline to beat, HAR is the best classical model at a 1 day horizon (about 7% lower QLIKE, significant for 7 assets out of 9), and gradient boosting adds another 7% at 1 and 5 days. Two linear controls then show that the trees are not the main source of that gain, and at 22 days no improvement over HAR is demonstrated. Every step is documented, with unit tests that include hand computed cases and look ahead leakage checks.

**[Fair rounding methods](https://github.com/Dimitri-Samaha/Fair-rounding-methods)**
How do you split n indivisible units among I recipients so each gets its exact share in expectation, the total is exactly n, and the randomness is minimal? I prove a sharp lower bound on the variance of any integer valued allocation, then derive and simulate multinomial, residual and stratified rounding. Systematic (stratified) rounding reaches the bound, while multinomial rounding injects about 30,000 times more variance at n = 100,000. The same problem is resampling in particle filters, lot constrained rebalancing and pro rata order allocation. Notebooks in French and English with fully executed outputs.

**[Le Régulateur, voice agent for stock shortages](https://github.com/Dimitri-Samaha/Hackathon_Stockline)**
Built with a team in 24 hours at the Stockline voice AI hackathon. The language model holds the conversation while deterministic code computes every allocation, so each decision is explainable and validated. A demand forecast backtested over 3 years flags 74% of shortage days at supplier order time, median voice latency dropped from 6.7 s to 1.42 s, and all 10 scripted call scenarios pass end to end.

**[AI Skills Lib](https://github.com/Dimitri-Samaha/Agent_Skill_Lib)**
I built a library of 1,275 ready made instruction sets for AI assistants, then tested it in small blind comparisons against the plain assistant. The results did not support the idea, so I stopped and published the code together with the full evaluation report and what I learned.

**muniQuant Championship 2026/27 qualifier** (team repository, private)
Live trading bots on a synthetic aluminium market, scored by Sharpe ratio: news event studies, calendar effects, split half validation and a rules engine that guarantees the minimum trade count. One of our bots reached a live Sharpe of 4.18 on a scored qualifier challenge.

## Academic work

* [`goal-setter`](https://github.com/Dimitri-Samaha/goal-setter) and [`django-website-01`](https://github.com/Dimitri-Samaha/django-website-01): Django applications with authentication, MySQL and SQLite back ends, small games, and a typing and equation speed test.
* [`personal-site`](https://github.com/Dimitri-Samaha/personal-site): Django backend of my portfolio site.
* [`lycee-homework`](https://github.com/Dimitri-Samaha/lycee-homework) and [`random-projects`](https://github.com/Dimitri-Samaha/random-projects): coursework in recursion, numerical methods, simulation and data structures (including an LRU cache and a Monte Carlo estimate).
* [`tkinter-widget-demos`](https://github.com/Dimitri-Samaha/tkinter-widget-demos), [`image-experiments`](https://github.com/Dimitri-Samaha/image-experiments), [`python-misc-scripts`](https://github.com/Dimitri-Samaha/python-misc-scripts): GUI and computer vision practice.

## Personal projects, built for fun

* [`chess-coach`](https://github.com/Dimitri-Samaha/chess-coach): a web app that analyses games with Stockfish, recognises openings from the ECO database and explains mistakes in plain language.
* [`sheet-to-piano-video`](https://github.com/Dimitri-Samaha/sheet-to-piano-video): turns MIDI files or PDF sheet music into falling tiles piano tutorial videos with synchronised audio (optical music recognition, FluidSynth, ffmpeg).
* [`pygame-chess`](https://github.com/Dimitri-Samaha/pygame-chess) with a Stockfish opponent, [`pygame-watermelon-game`](https://github.com/Dimitri-Samaha/pygame-watermelon-game) (a Suika style merge game with custom 2D physics), [`pygame-snake`](https://github.com/Dimitri-Samaha/pygame-snake), [`pygame-ping-pong`](https://github.com/Dimitri-Samaha/pygame-ping-pong), [`pygame-real-physics`](https://github.com/Dimitri-Samaha/pygame-real-physics) (orbital gravity sandbox), [`pygame-obstacle-dodger`](https://github.com/Dimitri-Samaha/pygame-obstacle-dodger).
* [`console-game-hub`](https://github.com/Dimitri-Samaha/console-game-hub) and [`face-position-game`](https://github.com/Dimitri-Samaha/face-position-game): terminal games and a webcam game built on OpenCV.
* [`password-manager`](https://github.com/Dimitri-Samaha/password-manager), [`tachycardia-tracker`](https://github.com/Dimitri-Samaha/tachycardia-tracker), [`expense-tracker`](https://github.com/Dimitri-Samaha/expense-tracker), [`note-taker`](https://github.com/Dimitri-Samaha/note-taker), [`to-do-list`](https://github.com/Dimitri-Samaha/to-do-list): small tools in Python and vanilla JavaScript.

## Experience

**Intern, Siren Analytics.** I developed and optimised Angular components for FENIX, a project delivered for a Lebanese public administration, which improved the application's performance and user experience, and researched reusable components shared across internal projects. A recommendation letter is available on request.
