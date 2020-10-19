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





