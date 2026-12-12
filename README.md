# OSRS Megarare Project

Information Science Project on Old School RuneScape (OSRS)
by Simon Spillane

- [Proposal](https://github.com/Simon0Spillane/OSRS_MEGARARE_PROJECT/blob/main/Osrs%20Project%20Proposal.pdf)
- [Main Project Notebook](https://github.com/Simon0Spillane/OSRS_MEGARARE_PROJECT/blob/main/Mega_Rares_Project.ipynb)
- [Update Finder Notebook](https://github.com/Simon0Spillane/OSRS_MEGARARE_PROJECT/blob/main/Update%20Finder.ipynb)
- [Report](https://github.com/Simon0Spillane/OSRS_MEGARARE_PROJECT/blob/main/report.md)

## Megarares
| Item |Item ID| Raid | Added |
|---|---|---|---|
| Twisted bow |20997| Chambers of Xeric (CoX) | 5 Jan 2017 |
| Scythe of vitur |22486| Theatre of Blood (ToB) | 7 Jun 2018 |
| Tumeken's shadow |27277| Tombs of Amascut (ToA) | 24 Aug 2022 |
| Obligator |34717| The Fractured Archive (TFA) | 20 Oct 2026 |

## Questions

1. What type of update has the biggest impact on Megarare prices?
2. Is it better to sell before or after an update?
3. What recommendations can be given to players looking to maximize their value?

## Why it matters

Video game economies represent real-world monetary value. Using the in-game bond system for comparison, 1 billion gold is worth roughly $800, and farming that amount can take anywhere from 100 to 400 hours of play. Knowing how updates move prices helps players understand the economy and save time and money.

## Data

- **Prices:** daily Grand Exchange price history for each item from the [Weird Gloop API](https://api.weirdgloop.org/).
- **Updates:** Raid blogs, polls, and releases from the [OSRS Wiki](https://oldschool.runescape.wiki/w/Category:Dates_in_RuneScape), collected with `Update Finder.ipynb` and cleaned by hand.

## Methods

1. **Data Gathering:** download each item's price history and combine it into one table.
   - Python with requests for API calls and pandas for cleaning and analysis
     
3. **Data Cleaning:**
   - Organized Updates by type as: Raid Release, Rewards Poll, Rewards Blog, or "Other"
   - Created 14 and 60 day price windows to measure changes in price
   - These windows are set to not overlap prioritizing Raids>Polls>Blogs>Other
  
   - Removed Tumeken's shadow's 300M placeholder price from before its release
   - Averaged the price to one value per item per day post Oct 2026
   - An item's first 90 days were not accounted for as the initial price is too volatile

## Visualizations
- **Full price history:** Price history with vlines showing the update type.
![Full price history for each megarare with update lines](Images/Full_Price_History.png)
- **Heatmap:** 14-day and 60-day % change for each item around each update, in date order.
![Heatmap of the 14-day and 60-day % change around updates at least 60 days apart](Images/heatmap.png)
- **Update type summary:** average size of the price change for each type of update.
![Scythe of vitur around the ToA release](Images/Scythe_ToA_release__Shadow_.png)
- **Trends that held:** updates where the 14-day and 60-day changes went the same direction.
![Updates where the price trend held from 14 to 60 days](Images/Trends.png)
- **60-day charts:** a close-up of an item's price around the raid releases, and around each item's biggest gain and loss.

## Findings

- Within 60 days, raid releases had the largest average price change, followed by reward polls, and reward blogs. Other raid updates, such as balance changes, also had sizable effects, but were less predictable.
- The ToA release had the biggest single impact: the Scythe of vitur's average price fell 33% over the following 60 days.
- The Twisted bow held or gained value at most updates. The Scythe and Shadow saw larger swings.
- Long-term price trends are not only due to these updates and should be looked at as one part of a greater whole.

## Limitations

- **Small sample:** only three raid cycles, and only the Twisted bow existed during ToB.
- **TFA is recent:** its release does not yet have a complete 60-day window.
- **Window lengths:** they were chosen by judgment, not statistically.
- **No baseline:** there is no comparison for how much prices move without updates.
- **Price data:** it comes from the GE guide price, and person-to-person trades are not included.
- **Other factors:** item sinks, GE tax, non-raid content and lateral progression also affect prices.

## How to run

Open `Mega_Rares_Project.ipynb` and run all cells.

### Files

| File | Description |
|---|---|
| `Mega_Rares_Project.ipynb` | Main analysis notebook |
| `Update Finder.ipynb` | Collects raid-related updates from the OSRS Wiki |
| `All_Mega_Price_Hist.csv` | Combined price history for all items |
| `Mega_Change_Percent.csv` | 14-day and 60-day % change around each update |

## Ethics
| Site | |
|---|---|
|Weird Gloop |[Terms of Serivce](https://weirdgloop.org/terms/)|
|Runescape Wiki| [Acceptable Use Policy](https://runescape.wiki/w/RuneScape:Real-time_Prices#Acceptable_use_policy)|
|OSRS |[Robots.txt](https://oldschool.runescape.wiki/robots.txt)|

All price data is public and does not contain personal user information.

## Acknowledgements

- Claude (Anthropic) was used to help with visualization formatting and code cleanup.
- Old School RuneScape is a trademark of Jagex Ltd. This project is not affiliated with Jagex.

