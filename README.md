# Does Qualifying Matter in Formula 1?

Does where you start determine where you finish? This project analyzes two seasons of Formula 1 data to find out how strongly qualifying position predicts race finishing position across different circuits, seasons, and drivers.

## Motivation

Just about four months ago, a friend of mine asked a small but life changing question. "Who do you think is going to be champ for F1 this year?" I looked at him in disgust. F1? The boring sport where cars just go around a silly track and absolutely nothing happens? I'll pass. But as I explained how F1 was the worst sport ever created, all my friend had to say was, "Just give it a try."

I wanted to prove him so wrong that I ended up watching the first race of the season. Then I immediately fell in love with the sport. I began looking into the history, past champions, the Verstappen vs Hamilton debate, and much more. My favorite driver ended up being Charles Leclerc, and in the end, this sport opened a whole new world for me.

There are many things that catch my eye about F1. The cars, the strategy, the tracks, the teams, the list goes on. But one thing stood out to me the most: how analytical the sport is. I have never seen a sport use statistics and data in their strategies as much as Formula 1. I am a man of numbers, and this sport is a sport of numbers.

As summer rolled around I began to lose myself. No internship, no transportation, no gym, no summer classes. The perfect recipe to become completely idle. But one day that changed. While watching the Austrian Grand Prix I noticed that many drivers barely moved from their qualifying spot. George Russell qualified P1 and finished P1. But Oscar Piastri jumped from P7 to P4, and Charles Leclerc qualified P2 only to DNF. That had me wondering: how much does qualifying position actually affect where a driver finishes the race?

Then it clicked. I study data science, and everything I had been learning in my courses, Python, pandas, data analysis, visualization, was exactly what I needed to answer that question. For the first time I had something I was genuinely excited to put my skills towards. 

That question became this project.

## Key Findings

**1. Leclerc is underperforming, not Ferrari**
Charles Leclerc finished an average of 2.43 positions worse than he qualified across both seasons, the worst mark on the entire grid. As a Leclerc fan I always blamed the car, but his teammate Carlos Sainz averaged just +0.25 in the same Ferrari. Same car, completely different outcomes. The data points to something in how Leclerc manages races specifically, whether that is strategy, incidents under pressure, or aggressive driving, rather than the equipment letting him down.

**2. Pole position is sticky, but P2 and P3 are not**
Across both seasons pole position converted to a race win 61% of the time on average. But P2 converted just 36% of the time and P3 dropped to only 18%. Once you are off the front row the chaos begins. Drivers in P2 and P3 are close enough to the leader to feel pressure but also have traffic behind them hunting them down, which likely leads to more aggressive strategy calls and higher risk decisions throughout the race.

**3. A closer title fight produces more predictable racing**
The overall correlation between qualifying and race position was 0.65 in 2021 and dropped to 0.59 in 2023, despite Verstappen being even more dominant in 2023. When the championship is on the line every race, drivers and teams play it safe and protect their positions. In 2023, with the title effectively decided early, the midfield became more chaotic as teams experimented freely with nothing to lose.

## How to Run It

**1. Clone the repository**
```bash
git clone https://github.com/deanxoubi/Formula1-Analysis
cd formula1-analysis
```

**2. Install the required libraries**
```bash
pip install fastf1 pandas matplotlib
```

**3. Open the notebook**
```bash
jupyter notebook F1-Analysis-Final.ipynb
```

**Note:** The first time you run the data loading cell it will take several minutes to download the race data from the FastF1 API. After that everything is cached locally and runs instantly.

## Libraries Used

- **fastf1** — pulls Formula 1 session data including qualifying and race results directly from the official API
- **pandas** — data manipulation and analysis
- **matplotlib** — data visualization and charting

## Data Source

All data is pulled from the FastF1 Python library, which connects to the official Formula 1 timing API. Seasons analyzed are 2021 and 2023, covering 22 races each for a total of 880 driver entries.

## Limitations

PosDiff as a metric has real weaknesses. It does not account for safety cars, weather, mechanical failures, or penalty driven position changes. A driver who loses positions due to a puncture looks identical in the data to one who simply got outdriven. Additionally only two seasons are analyzed, and excluding 2022 means the dataset skips a transitional regulation year that could add important context.

## What's Next

- Adding more seasons to make the findings more robust
- Incorporating lap time and tire data to build a more complete picture of race performance
- A circuit by circuit breakdown to identify which specific tracks are most and least predictable
- Separating DNFs and penalty driven position changes from genuine racing performancegit 