# The OGS ranking system

Often your rank goes down after you have won a few games and vice versa. This is confusing and feels illogical. This is because the OGS ranking system is based on a **15 game sliding window.** This sliding window only takes into account the **regular boards** (9x9, 13x13 and 19x19). Other board sizes, such as 25x25, 15x15, 12x7, etc., are not used in calculating your rank. Also other forms of **fantasy go games**, such as Diplomat Go, are not used to ascertain your rank.
All **types of games** (blitz, normal and correspondence) are included in calculating your rank.

## What is a 15 game sliding window?
The calculation of your rank is based on the last 15 games you played on a regular board. When you finish your 16th game, the first game used in calculation your previous rank falls out of the window and is replaced by the result of your 16th game. If that first game was a good result for you (winning of a higher ranked player) and it is replaced by a less good result in your 16th game (winning, losing to an equal or lower strength opponent), your rank will drop. Of course the opposite is also true.

## An example
Let's look at a fictional situation.
***
_Game  / Rank / Change_
_Number_
***
0 ~~~~~~ 1650 ~~~~~~   0

1 ~~~~~~ 1656 ~~~~~~   6

2 ~~~~~~ 1688 ~~~~~~  32

3 ~~~~~~ 1681 ~~~~~~  -7

4 ~~~~~~ 1685 ~~~~~~   4

5 ~~~~~~ 1685 ~~~~~~   0

6 ~~~~~~ 1660 ~~~~~~ -25

7 ~~~~~~ 1674 ~~~~~~  14

8 ~~~~~~ 1675 ~~~~~~   1

9 ~~~~~~ 1697 ~~~~~~  22

10 ~~~~~ 1681 ~~~~~~ -16

11 ~~~~~ 1700 ~~~~~~  19

12 ~~~~~ 1677 ~~~~~~ -23

13 ~~~~~ 1697 ~~~~~~  20

14 ~~~~~ 1707 ~~~~~~  10

15 ~~~~~ 1680 ~~~~~~ -27

16 ~~~~~ 1651 ~~~~~~ -29
***

## Ranking for nerds
The ranking system OGS uses is Glicko 2, which is based on ELO rating & further developed by professor Mark E. Glickman.
Further reading for math wizards:
- https://en.wikipedia.org/wiki/Go_ranks_and_ratings
- https://en.wikipedia.org/wiki/Elo_rating_system
- https://en.wikipedia.org/wiki/Glicko_rating_system
- http://www.glicko.net/glicko/glicko2.pdf



===
The ranking system
General Go Discussion
Aug 2015 - Hi there, I am real new at Go, but really like this complicated game and want to learn more. So how does the ranking system work on this website? How does one go up and down ranks? How does it all work? Thanks for your replies and answers! 

Ranking system
Support
18d - There ’ s been a lot of discussion about this circumstance in the rating tweaks announcement : https : / / forums . online - go . com / t / 2020 - rating - and - rank - tweaks - and - analysis / 28649 In short , the rating system uses a 15 - game sliding window . It so happens that when you won 3...


Ranking Differences Between Servers
General Go Discussion
Jul 2014 - Hi everyone, this topic has come up fairly often lately, so I will try to cover up our current thoughts as good as possible. A ranking system is a highly complex thing, and it is not very easy to implement. It takes time, and as the site grows bigger, some factors do change. Generally speak...

Rating Drop After Win by Timeout
OGS Development
Aug 2018 - ...ns. All of your past ranked games have been accounted for during this transition. Hello OGS! For the past several years we’ve been using a rating and ranking system based on Elo developed by the European Go Federation. It has served us reasonably well, but there have been some shortcomings when applying that syst...

Rating decrease after a win -is this supposed to happen?
Support
Jan 2019 - ...e doing something strange at first sight , but we are pretty confident it is working more or less correctly. The main source of confusion is that the ranking system is constantly recalculating your rank based on how the rank of your past opponents changed (to the extend of last 15 games). This is a good thing! Bu...

Is Glicko biased?
Support
Dec 2018 - ...e doing something strange at first sight , but we are pretty confident it is working more or less correctly. The main source of confusion is that the ranking system is constantly recalculating your rank based on how the rank of your past opponent changed (to the extend of last 15 games). This is a good thing! But...

2020 Rating and rank tweaks and analysis
Announcements
OGS Announcements
Jun 24 - ...eady have. So overall I’m pretty satisfied with our rating system and rank mapping, and I think we can pretty much consider this to be the rating and ranking system we’ll be using for the foreseeable future until someone smarter comes along with a better one. 2. Does it make sense to continue counting 9x9,...

OGS has a new Glicko-2 based rating system!
Announcements
OGS Announcements
Aug 2017 - ...ns. All of your past ranked games have been accounted for during this transition. Hello OGS! For the past several years we’ve been using a rating and ranking system based on Elo developed by the European Go Federation. It has served us reasonably well, but there have been some shortcomings when applying th...

Difference in ranks
Support
Jun 2019 - ...significant amount of ranked handicap being played. At OGS (as has been observed) we for some reason don’t play handicap by default. As a result, our ranking system would (theoretically) be prone to drift. It will take a large amount of time to notice this drift, even if it occurs, because “calibration” of...

Exact explanation of the calculation of the rank
Support
May 3 - The OGS site is lacking an exact calculation of the rank. I only find this explanation in the help: https://github.com/online-go/online-go.com/wiki/Getting-Started-%7C-Creating-and-Adjusting-Your-Account#your-rating GitHub https://github.com/online-go/online-go.com/wiki/Getting-Started-%7C-Creati...


Rank is meaningless
General Go Discussion
Mar 2019 - It seems your rank is very stable though: image Don’t really know how that rhymes with your critique… A little more serious: the ranking system here is a more volatile than on most other go servers. This has some pros and some cons, but the ranking system has been discussed at length a...

Rank Instability on OGS
OGS Development
Jun 2018 - There’s a big difference between ‘‘seems broken math’’ and ‘‘is broken math’’ , though. In simpler ranking systems might be true that if you lose a game your rank cannot increase. But Glicko is based on many more factors. It recalculates your new rank base...

Ranking system
Support
Aug 13 - ...the local cache, which doesn’t constantly refresh. Eventually, it will show your true rank, but right after the game, this may not happen. Before the ranking update, this could happen. How? Let’s say you, as a 6 kyu, win 5 games against 6 kyus. You then win a game against a 10 kyu. In this time, the kyus g...

Rank went down, but I won?
Support
Mar 2018 - ...one on demand on the client, with the server just returning a column of opponent Glicko ratings in addition to the user names, game results, and user rankings that it already returns. Alternately, just include the rankingadjustments in the deltas. That way, someone can look at the table, see that they won...

“The” explanation of why your rank can go down after winning a game
General Go Discussion
Jun 26 - I wish I was about to type a great explanation of why your rank can go down after you win one game. But I don’t clearly understand it - I have an inkling, but not a firm grasp. Can someone explain...

Exact explanation of the calculation of the rank
Support
May 3 - The OGS site is lacking an exact calculation of the rank. I only find this explanation in the help: https://github.com/online-go/online-go.com/wiki/Getting-Started-%7C-Creating-and-Adjusting-Your-Account#your-rating GitHub https://githu...


Your rating
To be able to provide equally matched and exciting games, we calculate the players' rank with a system based on Glicko II formula (https://en.wikipedia.org/wiki/Glicko_rating_system, http://www.glicko.net/glicko/glicko2.pdf, https://forums.online-go.com). When you start, your rank (next to your name) is displayed as "?" because the system has no information on your actual strength. This will quickly change if you play several ranked matches (usually about 5 are needed).

Although we calculate the rating in "Glicko points", for easier orientation the rank next to your name is converted to traditional kyu/dan. Kyu (a student rank) starts on 25k and as you get better you will eventually climb to 1k (which is the highest kyu rank). If you surpass this you will become a Dan (a master rank) and starting from 1d will grow up to a maximum of 9d.

