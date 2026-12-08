# OSRS Megarare Prices vs Game Updates

## Introduction

Old School RuneScape (OSRS) is the 2013 reboot of the Massively Multiplayer Online Role-Playing Game (MMORPG) RuneScape. It has roughly 400,000 average daily players ([OSRS Player Count](https://www.osrsplayercount.com/)), and many of those players have been playing since they were children. However, OSRS isn’t just a game; it’s also a living, breathing economy, complete with a centralized marketplace called the Grand Exchange. For this project I wanted to look at how game updates affected item prices on the Grand Exchange, and whether individual types of updates led to increases or decreases in value.

OSRS has thousands of publicly traded items, so I needed to narrow down which ones to look at. Most online games have coveted “chase” items, and OSRS is no exception. The very pinnacle of these items are the so-called Megarares. As of October 2026, four of them have been added to the game. Each Megarare is the best item in its category, and most players will work hundreds, or thousands, of hours to acquire one over their time playing RuneScape. Because Megarares are so sought after, players care deeply about their value, and the developers work to make sure all four keep their value over time. This makes them the perfect items to examine for this project.

To understand which updates I looked at, you need to know how Megarares are introduced to the game. These items come from endgame content called raids. A raid is a 20–30 minute piece of group content that has a small chance to reward players with a Megarare at the end. Raids are introduced to the players in stages:

1.  **Rewards blog.** A news post where the developers preview the upcoming raid and its proposed rewards. Blog posts give players their first look at what the raid and its items might be and drum up excitement for the content.

2.  **Rewards poll.** OSRS is unique in that it lets its players vote on which items get added to the game. Once an item has passed a rewards poll, players know for sure that it will be added.

3.  **Raid release.** The new content and items are added to the game, and players are finally able to obtain them.

Posts that don’t focus on rewards, such as a raid’s first look, are counted with the other updates. For this project I wanted to look at how each of these three stages led to a change in value for Megarares.

| **Raid**                    | **Released** | **Megarare**     |
|-----------------------------|--------------|------------------|
| Chambers of Xeric (CoX)     | 5 Jan 2017   | Twisted bow      |
| Theatre of Blood (ToB)      | 7 Jun 2018   | Scythe of vitur  |
| Tombs of Amascut (ToA)      | 24 Aug 2022  | Tumeken’s shadow |
| The Fractured Archive (TFA) | 20 Oct 2026  | Obligator        |

## Questions

My assumption was that introducing lateral progression, in the form of more Megarare items, would lead to a reduction or change in value for existing items. Megarares represent substantial investments of time and money, and video game economies can represent real dollar values to players. Using the in-game bond system for comparison, one billion gold represents roughly $800. A player using efficient methods of farming gold in game might expect this amount to take anywhere from 100 to 400 hours of game time. The underground gold market is substantially more affordable, but it comes with its own risks, like getting your account flagged or banned. I use a billion as an example here because the average price of a Megarare is roughly one billion gold.

To test my hypothesis, I asked three questions:

1.  What type of update has the biggest impact on Megarare prices?

2.  Is it better to sell before or after an update?

3.  What recommendations can I give to players looking to maximize their value?

### My hypothesis

Going into this project, I thought prices would be most affected by the introduction of new raid content. Each raid comes with a new Megarare, so I thought it was logical that those updates would result in the biggest change. On top of the lateral progression, new raids usually encourage the use of the new items. Developers want players to be excited for the hot new Megarare, so content is designed to encourage their use. Because of this, I expected an initial price peak as people flocked to the new content, followed by a gradual return to baseline as players went back to older content that already saw heavy use of existing items.

Other than raid releases, I expected the rewards blogs and polls, where the new items are first showcased to players, to have the biggest impact on item prices.

As for when to sell, going into this project I was agnostic. I never sell an item unless I have more than one, and I see overall account value as closer to an index fund than an investment portfolio. So I was curious to see what the data would show.

## Data Gathering

### Price data

I imported the items’ historical price data using the [Weird Gloop API](https://api.weirdgloop.org/) for Old School RuneScape. Once I had the data, I combined it into one dataframe with a row for each item and date.

### Updates

I scraped the update dates from the [OSRS Wiki](https://oldschool.runescape.wiki/w/Category:Dates_in_RuneScape), not from official Jagex posts. I gathered them using my Update Finder.ipynb, which put them in a CSV that I cleaned by hand. The list had fewer than 100 entries, so cleaning it by hand was simple and allowed me to remove any duplicates. I also removed posts from before the Chambers of Xeric release, as Megarares didn’t exist before then. This is how I classified them:

| **Type**     | **Description**                                              | **Line style**   |
|--------------|--------------------------------------------------------------|------------------|
| Rewards blog | The first look players get at items and changes before polls | Dotted line      |
| Rewards poll | Players voting on how items are added to the game            | Dashed line      |
| Raid release | When the new items become available to players               | Full line        |
| Other update | Any other raid update                                        | Faint black line |

Old School RuneScape runs regular polls that let players vote on new content. For raids specifically, Jagex posts regular blogs showing the proposed rewards. Then it holds an in-game poll where players vote yes or no on which items get added and how they should work. A question needs 75% of the votes to pass (70% after October 2022). The rewards poll is usually the point where players know for sure that a new Megarare is going to be added to the game, which makes these updates very relevant to the price of existing Megarares. Example poll: [Tombs of Amascut Rewards](https://oldschool.runescape.wiki/w/Poll:Tombs_of_Amascut_Rewards).

### Colors

In addition to using a specific line style for each type of update, I color coded each raid’s updates to match the item it introduced:

| **Raid**                    | **Item**         | **Color** |
|-----------------------------|------------------|-----------|
| Chambers of Xeric (CoX)     | Twisted bow      | Green     |
| Theatre of Blood (ToB)      | Scythe of vitur  | Red       |
| Tombs of Amascut (ToA)      | Tumeken’s shadow | Blue      |
| The Fractured Archive (TFA) | Obligator        | Orange    |

Hopefully this helps people who are unfamiliar with which item comes from where to assess each update at a glance. Experienced players will notice that the colors follow attack style: green for ranged, red for melee, blue for magic and orange for the second melee weapon. Because the Scythe and the Obligator share an attack style, I colored one red and the other orange.

## Data Cleaning

The main cleaning step was formatting the dates so there is a single day for each row. Two other steps were needed:

- Tumeken’s shadow has price data from before its release showing a steady 300M placeholder, which needed to be removed.

- Since October 2026, Grand Exchange prices have updated several times a day, so prices after that change are combined into a single daily average.

The Twisted bow has been around the longest, so it has the most days of data. Data on the Obligator is too new for a long-term understanding of its price, but it still lets us see how the other items behaved around its release.

## Methods

### Price windows

The price data for these items goes back years, so I needed to choose a limit for how far around each update to look. For this project I chose a 14-day and a 60-day price window. Each window takes the average price for the 14 or 60 days before an update and compares it with the average for the same number of days after it. This let me compare each update’s effect without trying to compare lifetime price histories. For every item and every update, the daily prices are cut into windows:

| **Window** | **Description**                   |
|------------|-----------------------------------|
| 14 day     | 14 days before or after an update |
| 60 day     | 60 days before or after an update |

Windows were only kept if they had data. Items just released in a raid have no “before” windows. The most recent raid had not been out for 60 days when I created the notebook, so its 60-day data is not included. I could have shortened the window, but I felt a two-month window was needed to get a good understanding of longer-term trends. One caveat is that trends that existed before an update can continue past it, so while these windows are a good indication, they don’t tell the entire story.

### Removing new items

New items within 90 days of their release were also removed from these windows. A new item’s price can change a lot while players find its market value, which makes the % change too inaccurate to be useful.

### Separating my Windows

Many of the updates also share a window. This is because a large patch is often followed by many smaller hotfixes and patches. I wanted to keep updates as independent as possible to help define clear gains and losses, so I created a priority system for the updates:

> **Raid release \> Rewards poll \> Rewards blog \> Other**

The visualizations use updates that are at least 60 days apart from each other. When updates are closer than that, the more important one is kept, following the order above.

## Results

### Update type

Using these parameters, I made a table showing the average absolute % change in price after each type of update, along with the number of item–update pairs behind each average.

| Update type | 14-day mean (%) | 14-day count | 60-day mean (%) | 60-day count |
|---|---|---|---|---|
| Raid release | 8.46 | 6 | 13.65 | 3 |
| Other | 4.04 | 18 | 9.37 | 18 |
| Rewards poll | 2.19 | 6 | 7.04 | 6 |
| Rewards blog | 2.21 | 9 | 3.86 | 9 |

This table supported my hypothesis that raid releases would have the biggest impact on prices. However, there were only three raid release values in the 60-day window, compared with many more for the catch-all “Other” category. The Other category also had a larger impact than both blogs and polls. I think this makes sense, as “Other” largely captures updates made to raid content well after its initial release. These updates are most likely balance patches designed to improve raid content. Other also has two to three times as many updates as the other categories, because it isn’t limited to the raid release schedule.

### Heatmap

Below is a heatmap of the % change in price surrounding each update:

![Heatmap of the 14-day and 60-day % change around updates at least 60 days apart](Images/heatmap.png)

The heatmap has one row per update (oldest at the top), using the updates at least 60 days apart. The left side shows the first 14 days and the right side shows 60 days. Main updates are labeled in their raid’s color, and other updates are labeled in black.

### Summation

Below is a simple sum of the totals in each column of the heatmap:

| Item | 14-day % change | 60-day % change |
|---|---|---|
| Scythe | -6.36 | 11.86 |
| Shadow | -8.27 | 8.09 |
| Tbow | 17.44 | 46.76 |

I summed the columns to visualize the total gains and losses. While this isn’t a good representation of long-term value change, it does point to some trends in updates.

The Scythe had both the biggest single drop and the biggest single increase in price. It looks like ToA hurt its value the most, and an update to CoX allowed it to recover most of that lost value.

Overall, the Twisted bow was the big winner. The summed 60-day changes were positive for all three items, while the Scythe and Shadow had moderate short-term (14-day) losses. I think a modest price increase over time points to solid game management by the developers. These items should be the gold standard for value in the game. It’s possible, looking at this, that the Twisted bow is too valuable compared with the rest.

### Trends

I also compared how well each initial 14-day change held over the 60-day window.

![Updates where the price trend held from 14 to 60 days](Images/Trends.png)

My logic here was to see whether the initial reaction continued after the update; having two points of reference gives a clearer picture than one. My choice of day ranges, however, was not based on any statistical method and could be changed.

The item with the most consistent gains was the Twisted bow. Unfortunately, the two large swings for the Scythe dominate this chart, and it might have been better to remove them and discuss them separately. The only raid release that had a large impact on price in the 60-day window was ToA, and that was mostly the Scythe. Overall, ToB and TFA had small impacts on these items’ 60-day price trends.

At the time of my notebook’s creation, the TFA release was only about seven weeks old, so it doesn’t have a 60-day trend yet. The chart above therefore does not include the TFA release, although it does include the TFA rewards blogs and poll.

### Full price history

Below is the full price history for these items:

![Full price history for each megarare with update lines](Images/Full_Price_History.png)

Keep an eye on the time scale when looking at these charts; they are listed in order of release. The clarity isn’t great for longer timeframes, but the more we zoom in on the price data, the better it looks.

Some trends do emerge, most notably the Twisted bow’s increase around ToA (blue). This started with the rewards blogs and grew to a peak in 2024. The other notable increase is in 2023, where you can see a grouping of black lines. This is where the update to CoX happened, and after it all three Megarares increased, with the Scythe gaining a huge amount of value.

However, the lifetime trends are mostly independent of the raid updates. For example, most recently in 2026, prices had already begun to drop before the release of TFA. To me this indicates that while raid updates have a large impact on the game, these items’ prices are not solely tied to their use in raids.

### A closer look at the biggest changes

Looking closer at the biggest changes gives a better understanding of each update’s impact. The Scythe’s average price fell 19% in the 14 days after the ToA release and 33.1% over 60 days:

![Scythe of vitur around the ToA release](Images/Scythe_ToA_release__Shadow_.png)

The ToA release coincides with the largest drop in the Scythe’s price, which makes it the most likely cause.

The CoX update, on the other hand, was followed by a substantial increase. You can even see where the proposal blog on the second on the left was posted, and the steady increase after it.

![Scythe of vitur around the Chambers of Xeric Changes](Images/Scythe_Chambers_of_Xeric_Changes.png)

Raids had the biggest immediate impact on item prices. The most recent raid release shows what that looks like:

![Scythe of vitur around the TFA release](Images/Scythe_TFA_release__Obligator_.png)

![Tumeken's shadow around the TFA release](Images/Shadow_TFA_release__Obligator_.png)

![Twisted bow around the TFA release](Images/Tbow_TFA_release__Obligator_.png)

The raid release charts show the most direct relationship between these updates and the loss or gain in value. My notebook contains more of these 60-day charts for other comparisons, but these give a good indication of how updates change prices. The 60-day windows are a good visual example of updates’ impact on short- to medium-term prices in the game.

## Conclusions

At the start of this project, I had three main questions.

### What type of update has the biggest impact on Megarare prices?

I think I answered this question, at least within my defined windows. The update windows showed that raid releases, then rewards polls, then rewards blogs had the biggest impact on price within 60 days. Other updates also had a significant impact, but those are largely at the developers’ discretion and are not directly tied to the process of introducing new items into the game.

### Is it better to sell before or after an update?

It depends on whether the new raid makes your item less useful. In my data, the clearest drops for older items came around the rewards poll rather than in the last weeks before release. In the TFA cycle, the Twisted bow, Scythe and Shadow fell 8.2%, 7.3% and 6.1% in the 60 days after the rewards poll (August 2026), well before the Obligator came out in October. Items that the new raid favored went the other way: the Twisted bow rose about 5% in the 14 days after both the ToA and TFA releases. So if you are going to sell an item that a new raid is likely to replace, it seems best to sell around the rewards poll rather than waiting for the release.

Updates to existing raid content often increased value, most clearly the 2023 CoX changes, though not always: the Theatre of Blood: New Modes update was followed by 60-day drops of 13% for the Twisted bow and 12% for the Scythe. My assumption is that developers want these items to feel important, so later updates are often designed with player strategies in mind, leading to increased value.

### What recommendations can I give to players looking to maximize their value?

Unless a player is fabulously wealthy in game, I would never recommend using these items as investments. For regular players, keeping one of each at all times seems like a must if they want to be prepared for new updates. However, if a player could choose only one of these items, I would recommend the Twisted bow, as it has held its value best over time.

### Looking ahead

Both the Obligator and the Scythe are melee weapons; they are the only two Megarares that share an attack style. My hypothesis for the future is that they will affect each other’s value more than the Shadow and Twisted bow over time. However, since the Obligator is less than two months old, I can’t look at a long-term trend for it yet.

While I wouldn’t say these items return to baseline, they do seem to follow longer-term trends. The Twisted bow has been the most stable, while the Scythe and Shadow have seen large swings. Right now the Shadow is slowly losing value, but if the Scythe is any indication, the developers will probably update the item or the content that uses it to increase its value. So if you’re OK with waiting years to see a profit of around 50% on your investment, I think Jagex will probably try to get the Shadow back over 1B in the future.

## Limitations

- **Only raid updates.** This project only looked at raid-related updates, which does not give a complete picture of the game as a whole. I suspect a lot of these items’ value comes from unrelated content. Other possible reasons for price changes include item sinks and the GE tax, increased lateral progression and non-raid updates. OSRS is a living, breathing economy.

- **Small sample size.** There have been only three raid cycles with an older Megarare to compare, and only the Twisted bow existed during ToB.

- **Existing trends.** A price trend that started before an update can continue past it, so a window’s change is not always caused by the update.

- **Remaining overlap.** Keeping updates 60 days apart stops the “after” windows from overlapping, but one update’s “after” window can still share days with the next update’s “before” window.

- **Incomplete TFA data.** The TFA release does not have a full 60-day window yet.

- **GE data only.** Not all trades are in the Grand Exchange data; players might trade person to person to avoid taxes. The data also follows the GE guide price for items that trade only a few times a day.

- **Changes outside raid updates.** The Shadow lost about half its value from 2024 to 2026 outside of major raid updates.

- **Window lengths.** The 14 and 60 day windows were chosen based on my judgement rather than a concrete statistical reason, so other windows might give better results.

Claude was used to convert this document to markdown. 
