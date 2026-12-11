# Awesome Football  (Open Datasets & Open Source Apps)

A collection of awesome football (national teams, clubs, match schedules, players, stadiums, etc.) datasets

**Contributions welcome. Anything missing? Send in a pull request. Thanks.**

## Awesome Series @ Planet Open Data

[World (Countries, Cities, Codes, ...)](https://github.com/planetopendata/awesome-world) •
[Football (Clubs, Players, Stadiums, ...)](https://github.com/openfootball/awesome-football) •
[SQLite (Tools, Books, Schemas, ...)](https://github.com/planetopendata/awesome-sqlite)

# Awesome Football   (Open Datasets & Open Source Apps)

A collection of awesome football (national teams, clubs, match schedules, players, stadiums, etc.) datasets

## V3 -  What's News in 2026?

### World Cup 2026 
- [Onside World Cup 2026 model outputs](https://onsidearena.com/data) - model predictions (open data); per-match win/draw probabilities, champion odds (10,000-run Monte Carlo simulation) and the full 104-match schedule as CC BY 4.0 CSVs, refreshed through the tournament; includes a [public graded accuracy record](https://onsidearena.com/world-cup-2026/model-record) and a [Kaggle mirror](https://www.kaggle.com/datasets/wr0027/world-cup-2026-predictions-onside-model-outputs)

- [uanalyse World Cup 2026 predictions](https://github.com/uanalyse/world-cup-2026-predictions) - daily, timestamped forecasts published before kickoff; per-match win/draw/loss probabilities and expected goals, plus tournament probabilities (reach each stage, champion) from a 10,000-run Monte Carlo group stage with the knockout bracket solved exactly by dynamic programming (computed, not sampled). Append-only, signed CC BY 4.0 CSVs, refreshed daily through the tournament, with a live [interactive portal](https://uanalyse.co.uk/world-cup-2026). Widely used: 300+ repo clones in two weeks, plus independent bracket and Kicktipp projects building on it.

- [World Cup AI Forecast](https://worldcupaiforecast.com/) - multilingual World Cup 2026 forecast and analysis dashboard with match win probabilities, score predictions, group standings, lineup notes, completed-match backtesting, transparent [methodology](https://worldcupaiforecast.com/methodology-en.html) and [data-source notes](https://worldcupaiforecast.com/data-sources-en.html). Entertainment-only informational analytics.
- [FootyTips World Cup backtest](https://github.com/tuofangzhe/footytips-worldcup-backtest) - reproducible backtest of an open Elo + Poisson (Dixon-Coles) model across all 22 World Cups (1930-2022, 964 matches): 56.6% win/draw/loss hit rate, replayed walk-forward from the CC0 [martj42 dataset](https://github.com/martj42/international_results) with no future data. ~250 lines, zero dependencies, `npm run backtest` reproduces the numbers; live 2026 picks [settled publicly](https://footytips.io/track-record/) after each match, including the misses.

- [World Cup 2026 Tour schedule dataset](https://ay-worldcup2026.zeabur.app/dataset) - all 104 fixtures with UTC kickoff times, match pages, CSV/JSONL snapshots, a free local-time JSON API, OpenAPI spec, ICS calendar feed, and [Hugging Face](https://huggingface.co/datasets/abaiii168/world-cup-2026-tour-match-schedule) / [Kaggle](https://www.kaggle.com/datasets/ayworldcup2026/world-cup-2026-tour-match-schedule) mirrors.

- [World Cup 2026 Player Data](https://github.com/risingtransfers/world-cup-2026-data) - all 48 squads (1363 players) with per-90 stats and AI player similarity examples. CC BY 4.0.

- [WC2026 Live Tracker](https://github.com/Krymets/wc2026) - Live scores, goals & cards by minute, group standings, knockout bracket and player stats for all 104 matches. Single HTML file, no dependencies, auto-updates via ESPN API.

- [lefProg/claudial](https://github.com/lefProg/claudial) - a small fun project that lets you see live updates for the 2026 World Cup right in your Claude Code status line.

- [TopScorers World Cup 2026](https://www.top-scorers.com/en/mundial-2026) - live top scorers, assists and the Golden Boot race for the 2026 World Cup, plus group standings, results and the full 104-match schedule. Bilingual (EN/ES), free, no signup.

## V2 -  What's News in 2022?

[**jfjelstul/worldcup**](https://github.com/jfjelstul/worldcup)

The Fjelstul World Cup Database is a comprehensive database about the FIFA World Cup created by Joshua C. Fjelstul, Ph.D. that covers all `21` World Cup tournaments (1930-2018). An update with data on the 2022 World Cup in Qatar will be available soon. The database includes `27` datasets (approximately 1.1 million data points) that cover all aspects of the World Cup.

[**JaseZiv/worldfootballR**](https://github.com/JaseZiv/worldfootballR)

This package is designed to allow users to extract various world
football results and player statistics from the following popular football (soccer) data sites:

- FBref
- [Transfermarkt](https://www.transfermarkt.com/)
- [Understat](https://understat.com/)
- [Fotmob](https://www.fotmob.com/)

Since the release of `v0.5.3`, the library now supports very rapid
loading of pre-collected data through the use of `load_` functions.

The data available for loading is stored in the `worldfootballR_data`
repository. The repo can be found
[here](https://github.com/JaseZiv/worldfootballR_data).

[**dcaribou/transfermarkt-datasets**](https://github.com/dcaribou/transfermarkt-datasets)

this project aims for three things:

1. Acquire data from transfermarkt website using the [trasfermarkt-scraper](https://github.com/dcaribou/transfermarkt-scraper).
2. Build a **clean, public football (soccer) dataset** using data in 1.
3. Automatage 1 and 2 to **keep these assets up to date** and publicly available on some well-known data catalogs.

Checkout this dataset also in: 
[Kaggle](https://www.kaggle.com/davidcariboo/player-scores),
[data.world](https://data.world/dcereijo/player-scores),
[streamlit](https://transfermarkt-datasets.herokuapp.com/),
[awesome-public-datasets](https://github.com/awesomedata/apd-core/blob/master/core/Sports/Transfermarkt-Datasets.yml)

[**somdeep/Statball**](https://github.com/somdeep/Statball)

Football (soccer) stats analyser from top 5 european leagues with data obtained from Fbref and Statsbomb.

Fbref : https://fbref.com/en/comps/Big5/Big-5-European-Leagues-Stats

Statsbomb : https://statsbomb.com/

[**probberechts/soccerdata**](https://github.com/probberechts/soccerdata)

SoccerData is a collection of wrappers over soccer data from `Club Elo`_,
`ESPN`_, `FBref`_, `FiveThirtyEight`_, `Football-Data.co.uk`_, `SoFIFA`_ and
`WhoScored`_. You get Pandas DataFrames with sensible, matching column names
and identifiers across datasets. Data is downloaded when needed and cached
locally.

To learn how to install, configure and use SoccerData, see the
`Quickstart guide <https://soccerdata.readthedocs.io/en/latest/usage.html>`__. For documentation on each of the
supported data sources, see the `example notebooks <https://soccerdata.readthedocs.io/en/latest/datasources/>`__ and `API reference <https://soccerdata.readthedocs.io/en/latest/reference/>`__.




## V1  - Before 2022


Note: :octocat: stands for the GitHub page and :gem: stands for the RubyGems page.


## Football Data Guides / Articles

_Where's the open football data?_

- [Guide to Football Data and APIs](http://www.jokecamp.com/blog/guide-to-football-and-soccer-data-and-apis/) - The Definite Football Data List collected by Joe Kampschmid  
- [Article: Using open football data - Get ready for the World Cup in Brazil 2014 @ The Data Wrangling Blog (Open Knowledge Foundation (OKFN) Labs)](http://okfnlabs.org/blog/2014/05/06/open-data-world-cup.html) by Gerald Bauer

## Football Datasets

- [Football & Basketball Results](https://github.com/marksixdata/football-basketball-results) - Results for 50 football competitions and 4 basketball leagues in CSV with English and Chinese team names, updated daily. CC BY 4.0.
- [Football Charts open results dataset](https://www.football-charts.com/data#free) - full-time and half-time scores plus the minute of every goal for 93 leagues (2022–2026), including third and fourth tiers and four women's leagues; CC BY 4.0 with a DOI ([Zenodo](https://doi.org/10.5281/zenodo.22295583), [Kaggle](https://www.kaggle.com/datasets/damirdevetak/football-charts-93-leagues-results-goal-timing)); free JSON API and MCP server for the current and previous season, no key needed
- [korean-football-team-names :octocat:](https://github.com/dwoony0909-tech/korean-football-team-names) - English → Korean club name mapping for 264 European clubs (CC0), keyed on football-data.org names

### World Cup
- [openfootball/world-cup :octocat:](https://github.com/openfootball/world-cup)
- [import-io/worldcup2014 :octocat:](https://github.com/import-io/worldcup2014) - World cup data
- [estiens/world_cup_json :octocat:](https://github.com/estiens/world_cup_json) - rails backend for a scraper that outputs World Cup data as JSON
- [sanand0/fifadata :octocat:](https://github.com/sanand0/fifadata) - scraping FIFA world cup data
- [pratapvardhan/FIFAWorldCup :octocat:](https://github.com/pratapvardhan/FIFAWorldCup) - FIFA World Cup data includes teams data, squad formations, clubs dominance
- [World Cup match scorelines, 2010-2026](https://jacobiusmakes.github.io/parlayapi-notebooks/world-cup-scorelines-duckdb/#load-the-matches-in-python) - 360 OpenFootball match records with separate regulation, extra-time and shoot-out scores, available as CSV, Parquet and a Croissant descriptor.

### England
- [engsoccerdata :octocat:](https://github.com/jalapic/engsoccerdata) - all top 4 tier football matches in England 1888-2014; collected by James Curley

### Misc
- [jokecamp/FootballData :octocat:](https://github.com/jokecamp/FootballData) - a hodgepodge of JSON and CSV football data
- [llimllib/soccerdata :octocat:](https://github.com/llimllib/soccerdata) - a collection of soccer results
- [milkysunshine91/sport_db.Football :octocat:](https://github.com/milkysunshine91/sport_db.Football) - general purpose football database
- [orlandoaleman/FootballAppResources :octocat:](https://github.com/orlandoaleman/FootballAppResources)
- [Football Betting Predictions - Fully Settled Log (Kaggle)](https://www.kaggle.com/datasets/aibettingtips/football-betting-predictions-fully-settled-log) - football predictions settled against real final scores (losses included) with odds, closing odds and closing-line value per pick; CC BY 4.0
- [Korean League Standings API (GOLMUN TV)](https://thesportswave.net/developers) - free JSON standings for K League 1 and 2 (Final A/B split and regular season) with English team names; no key, CORS enabled; also covers Korean baseball, basketball and volleyball
- [Sports Data Platform Python Examples :octocat:](https://github.com/ponkratenkodenis-dot/sports-data-platform-python-examples) - MIT-licensed Python and pandas scripts (historical standings 1938-2026, match stats without zero-padding, closing-odds CLV and SQLite cursor sync) for the [Sports Data Platform OpenAPI 3.1 API](https://sportsdataplatform.me/docs) (free Sandbox tier)
 
## Stadium Datasets

- [openfootball/stadiums :octocat:](https://github.com/openfootball/stadiums)

## ⚽ Football Culture & Fan Experiences

This section documents the unique match day culture, traditions, and fan community experiences of England's non-league football pyramid (National League and below).

### The 3 A's Framework

Non-league football thrives on three principles:

| Principle | Description |
|-----------|-------------|
| **Affordability** | 4–8× cheaper than the Premier League — a full matchday costs £12–25 vs £50–148 |
| **Accessibility** | Walk-on gates, no ticket lotteries, no membership queues. Just turn up and pay. |
| **Accountability** | Volunteer-run clubs where the chairman sits next to you and the manager is in the bar at full time. |

### 13 Core Match Day Traditions

1. The Pub Signal — Meet at the local pub 90 min before kick-off
2. The Walk to Ground — Stroll from pub to stadium, banter about last week's result
3. The Turnstile Ritual — No membership cards; just drop coins in the slot
4. Pie, Mash & Gravy — The undisputed pre-match meal
5. The Social Club — Traditional clubs where fans gather, drink, and socialise
6. The Terraces — Standing where you like, no segregation, change ends at half-time
7. Manager's Half-Time Chat — Managers address the crowd from the tunnel
8. The Programme Ritual — Buying a paper programme for £3–5
9. Post-Match Digestion — Lingering to soak up the atmosphere
10. The Pub Finish — Post-match pint debating the result
11. Away Day Reception — Small but passionate crowds welcomed with hospitality
12. Community Connection — Players know fans by name; clubs support local identity
13. The 12th Man Spirit — Volunteers who are fans first, workers second

### Perfect Match Day Timeline

| Time | Activity |
|------|----------|
| 11:00 | Meet at the local pub; first pint |
| 12:00 | Walk to ground; grab a pie |
| 12:30 | Arrive; buy programme and ticket |
| 13:00 | Eat pie & mash at the clubhouse |
| 13:30 | Take your place on the terraces |
| 14:00 | Kick-off! |
| 15:45 | Half-time; manager's chat from the tunnel |
| 16:30 | Full-time; celebrate/commiserate on the pitch |
| 17:30 | Walk to pub; settle the debate |
| 18:00 | Pub finish; plan the next away day |

### Key Stats at a Glance

| Stat | Non-League | Premier League |
|------|------------|----------------|
| Matchday cost (full) | £25–44 | £70–148 |
| Fans attending in person | 73% | 21% |
| Fans caring only about result | 23% | 69% |
| PL fans open to NL attendance | 55% | — |

### Fan Sentiment Highlights

> "Non-league football forges a connection you simply don't find in the top divisions. It has nothing to do with glory or riches. It's about belonging." — _The Non-League Football Paper_

> "The best part of the non-league experience is the freedom of movement. Most grounds let you stand wherever you like, no assigned seats, no barrier between you and the action." — _The Non-League Football Paper_

> "Non-league supporters are making an active, positive choice to engage with their local club." — _LiveScore, 2026_

### Community Discussion Platforms

| Platform | Members | Focus |
|----------|---------|-------|
| [r/nonleaguefootball](https://www.reddit.com/r/nonleaguefootball/) | 30k+ | General non-league discussion, away days, photos |
| [r/nonleague](https://www.reddit.com/r/nonleague/) | 40k+ | Broad non-league coverage, news, memes |
| [r/NationalLeague](https://www.reddit.com/r/NationalLeague/) | 15k+ | Vanarama National League divisions |
| [r/CasualUK](https://www.reddit.com/r/CasualUK/) | 3M+ | Casual football culture incl. non-league |
| [NonLeagueMatters](https://www.nonleaguematters.co.uk) | — | Dedicated forums for National League and below |
| [TheFans.io](https://thefans.io) | — | Fan voice and community |

### Notable Recognition (2025–2026)

- **FSA Away Day Experience Award 2025**: Falmouth Town AFC 🏆
- **FSA Away Day Experience Award 2024**: Kidsgrove Athletic
- **FGG Best Away Days 2026**: Falmouth, Halifax, Torquay, Farnham Town, Lewes FC
- **Non-League Day 2026**: 15th anniversary; PL investing £23.6M + £207M grassroots

### Top 5 Recommended Away Days for 2026

| # | Club | Ground | Notable For |
|---|------|--------|-------------|
| 1 | [Falmouth Town](https://www.falmouthtownfc.com) | Bickland Park | FSA Away Day Award 2025; Cornish hillside setting; pasties |
| 2 | [FC Halifax Town](https://www.fchalifax.co.uk) | The Shay | 14,000 capacity; Football League feel; Halifax town centre |
| 3 | [Torquay United](https://www.torquayunited.co.uk) | Plainmoor | English Riviera setting; beaches & seaside pubs |
| 4 | [Farnham Town](https://www.farnhamtownfc.com) | Memorial Ground | Town-centre location; innovative ticket pricing; quality food |
| 5 | [Lewes FC](https://www.lewesfc.com) | The Dripping Pan | Scenic South Downs setting; craft beer; locally sourced food |

### Breaking the Insulation Gap

55% of Premier League fans are open to attending non-league matches — but **4 in 10 can't name their local non-league club**. The biggest incentive? An invitation from a friend or family member. This is the "insulation gap" — the professional game has built a buffer that keeps casual fans from discovering the authentic, affordable, community-driven football on their doorstep.

### Recent Articles & Guides

- [The Perfect Matchday: A Beginner's Guide](https://www.thenonleaguefootballpaper.com/guest-posts/604687/the-perfect-matchday-a-beginners-guide-to-the-non-league-experience/) — The Non-League Football Paper (Feb 2026)
- [Boosting Your National League Fan Experience: 7 Golden Tips](https://www.thenonleaguefootballpaper.com/guest-posts/443731/boosting-your-national-league-fan-experience-7-golden-tips/) — The Non-League Football Paper (Aug 2023)
- [Best Away Days in Non-League: Top 5 2026](https://footballgroundguide.com/news/best-away-days-in-non-league-football-our-top-5-ranked-from-national-league-to-step-4.html) — Football Ground Guide (Mar 2026)
- [FSA Away Day Experience Awards](https://thefsa.org.uk/news/who-gets-your-nod-for-non-league-away-day-of-the-year/) — Football Supporters' Association
- [Non-League Fan Survey](https://www.livescore.com/en/media/non-league-fan-survey/) — LiveScore (2026)
- [Fan Culture in the National League North](https://energeo-project.eu/fan-culture-in-the-national-league-north-a-deep-dive/) — Energeo Project
- [The 3pm Blackout Debate](https://www.livescore.com/en/media/non-league-fan-survey/) — LiveScore

See the full research document: **[NON-LEAGUE-MATCHDAY-CULTURE.md](NON-LEAGUE-MATCHDAY-CULTURE.md)**

## Football Apps

_Open source apps for match scores, picks, predictions, office pools, and more_

- [worldcup-2014 gem :octocat:](https://github.com/hpoydar/worldcup-2014), [:gem:](https://rubygems.org/gems/worldcup-2014) - provides command line access to World Cup 2014 information and results
- [world_cup_cli gem :octocat:](https://github.com/jameswilliamiii/world_cup_cli), [:gem:](https://rubygems.org/gems/world_cup_cli) - a command line interface that provides you the latest group table standings, scores, and see upcoming matches from the 2014 World Cup

- [fatiherikli/worldcup :octocat:](https://github.com/fatiherikli/worldcup) - World cup results for hackers; uses Soccer For Good API

- [Huang-Wei/2014 :octocat:](https://github.com/Huang-Wei/2014)

- [rtopitt/bolao2014 :octocat:](https://github.com/rtopitt/bolao2014) - Bolão PiTTlândia Copa do Mundo 2014

- [rtopitt/bolao :octocat:](https://github.com/rtopitt/bolao) - Bolão Copa 2010

- [threefunkymonkeys/funky-world-cup :octocat:](https://github.com/threefunkymonkeys/funky-world-cup) - a match predictions website for the FIFA World Cup, that allows you to create groups so you can play with your friends defining prices

- [malagant/tipptop :octocat:](https://github.com/malagant/tipptop) -  world cup 2010 betting game; W-JAX Challenge

- [soccer_league :octocat:](https://github.com/mrjabba/soccer_league) - a rails application designed to manage soccer leagues, specifically teams, players and their stats

- [standings gem :octocat:](https://github.com/scottluptowski/standings), [:gem:](https://rubygems.org/gems/standings) - view European football (e.g. the English Premier League, English Championship, Scottish Premier League, La Liga, Ligue 1, Serie A, and Bundesliga) standings from your terminal.

- [ahs85/bundesliga_predictions :octocat:](https://github.com/ahs85/bundesliga_predictions) - predictions of the Deutsche Bundesliga (football league) season 2012/13

- [architv/soccer-cli](https://github.com/architv/soccer-cli) - command line tool for league table standings, match scores and more (in Python) using an HTTP JSON API


- [4teamwork/ftw.footballchallenge :octocat:](https://github.com/4teamwork/ftw.footballchallenge) - an online football bet game based on plone

- [sigi/bookie :octocat:](https://github.com/sigi/bookie) - a rails application to manage a soccer betting community or office pool

- [kdungs/tippspiel :octocat:](https://github.com/kdungs/tippspiel) - bet on football games with your friends

- [chipsmachine/bltippspiel :octocat:](https://github.com/chipsmachine/bltippspiel) - Bundesliga betting game (tippspiel)

- [chrenkot/Austrian-Bundesliga :octocat:](https://github.com/chrenkot/Austrian-Bundesliga) - a little open source android app for gathering information about the austrian bundesliga

- [rodmoioliveira/football-graphs :octocat:](https://github.com/rodmoioliveira/football-graphs) - Some visualizations on passing networks
* [Last season comparison](https://compare-last-season.netlify.app), [:octocat:](https://github.com/nurgasemetey/compare-last-season) - Last season comparison tool
- [Scorewit](https://www.scorewit.com) - free daily football trivia plus computed World Cup and English top-flight reference pages, built on openfootball worldcup + england data (attribution: https://www.scorewit.com/llms.txt)
- [Matchday Passport](https://allenwu-blip.github.io/matchday-passport/) - free iOS app that turns every match you attend into a collectible passport stamp (ground, date, score, both nations' flags, a different ink per competition); fixtures across twelve competitions sync daily from [football-data.org](https://www.football-data.org) with in-app attribution, and every fixture gets a page where fans who were there share photos and video; no ads, tracking or analytics; [App Store](https://apps.apple.com/us/app/matchday-passport/id6792546917)
- [PunditBench](https://punditbench.com/?utm_source=github&utm_medium=awesome_list&utm_campaign=football_llm_benchmark) [:octocat:](https://github.com/teemula35/punditbench) - pre-registered benchmark of football forecasts from 40+ language models; picks are locked before play, source-linked, and scored afterward (18+, informational only, no tips)
- [vereinsweg.de](https://www.vereinsweg.de/) - free, ad-free German-language history of 129 German football clubs, match by match: season timelines, league positions, coaches, players and a daily quiz; uses openfootball/deutschland data (CC0, with attribution); data downloads per club as JSON and CSV

## Meta

**License**

The awesome list is dedicated to the public domain. Use as you please with no restrictions whatsoever.

**Questions? Comments?**

Yes, you can. More than welcome.
See [Help & Support »](https://github.com/openfootball/help)
