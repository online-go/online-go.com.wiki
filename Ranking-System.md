 WORK IN PROGRESS!

# The OGS ranking system

A go player who just learned the rules will not be of the same strength compared to a player who has been playing for years. 

In order to distinguish between different players, ranks are assigned to individual players. This helps players find matches with people of appropriate skill. The strength of a go player is ranked according to their results in competition with other ranked players. You would expect that a player's rank increases when they win a game and decreases when they lose a game. However the ranking system OGS uses (Glicko 2) that works in a different way.

You have probably noticed that sometimes your rank goes down after you have won a few games and vice versa. This is confusing and feels illogical. This is because the OGS ranking system is based on a **15 game sliding window.** This sliding window only takes into account the **regular boards** (9x9, 13x13 and 19x19). Other board sizes, such as 25x25, 15x15, 12x7, etc., are not used in calculating your rank. Also other forms of **fantasy go games**, such as Diplomat Go, are not used to ascertain your rank. All **types of games** (blitz, normal and correspondence) are included in calculating your rank.

## What is a 15 game sliding window?
The calculation of your rank is based on the last 15 games you played on a regular board. When you finish your 16th game, the first game used in calculating your previous rank falls out of the window and is replaced by the result of your 16th game. If that first game was a good result for you (winning of a higher ranked player) and it is replaced by a less good or bad result in your 16th game (winning, losing to an equal or lower strength opponent), your rank will drop. Of course the opposite is also true.

## An example
Let me clarify it with an example. Suppose a machine automatically places crates on a conveyer belt and that this belt only has place for 5 crates. When the machine places the sixth crate, the first one has fallen off the belt. Not all the crates have the same weight.
In the following table you see the crates' weight that are on the belt. With each new crate that is placed on the conveyor belt, the total weight on the belt changes.

|1.  | 2.  | 3.  |4.   |5.   |6.   |7.   |8.   |Total|
-----|-----|-----|-----|-----|-----|-----|-----|-----|
|20  |16   |22   |19   |25   |     |     |     |102  |
|    |16   |22   |19   |25   |13   |     |     |95   |
|    |     |22   |19   |25   |13   |27   |     |106  |
|    |     |     |19   |25   |13   |27   |18   |102  |

If you replace the crates total weight by rating, you see what is happening.This is very simplistically why ratings sometimes change in an unexpected way.

## Miscellaneous 
- When you start playing at OGS you have no ranking yet, so your rank (next to your name) is displayed as "?". The system has no information on your actual strength yet. This will quickly change if you play several ranked matches (usually about 5 are needed).
- The rating is calculated in Glicko points. To make it easier for you the Glicko-rating is converted to the traditional kyu and dan. When you just have learned the rules and started playing, your rank starts on 25k and as you get better you will eventually climb to 1k (which is the highest kyu rank). If you surpass this you will become a dan (a master rank) and starting from 1d will grow up to a maximum of 9d.
- Ranking systems are never perfect. On the OGS forums there are literally dozens of topics dealing with ranking. The ranking system at OGS is continually under review, but change is necessarily slow. So every once in a while you will come across a topic like _I won three games in a row, but my ranking went down. How is this possible?_ 

## Further reading
- [Go ranks & ratings](https://en.wikipedia.org/wiki/Go_ranks_and_ratings)
- [ELO rating](https://en.wikipedia.org/wiki/Elo_rating_system)
- [Glicko rating](https://en.wikipedia.org/wiki/Glicko_rating_system)
- [Glicko explained](http://www.glicko.net/glicko/glicko2.pdf)
- [Introduction of Glicko 2 on OGS forums](https://forums.online-go.com/t/ogs-has-a-new-glicko-2-based-rating-system/13058)



============


ranking• a position in a hierarchy or scale.

rating =a classification or ranking of someone or something based on a comparative assessment of their quality, standard, or performance.


Let's look at a fictional situation. The ranking system OGS uses is Glicko 2, which is based on ELO rating & further developed by professor Mark E. Glickman (see Further reading). 

Nr. refers to _number of the game played_, Rank to _overall ranking_ and Change to _points you earned or lost after a game_.

Nr. | Rank | Change |
----|------|--------|
0   | 1650 | 0      |
1   | 1656 | 6      |
2   | 1688 | 32     |
3   | 1681 | -7     |
4   | 1685 | 4      |
5   | 1685 | 0      |
6   | 1660 | -25    |
7   | 1674 | 14     |
8   | 1675 | 1      |
9   | 1697 | 22     |
10  | 1681 | -16    |
11  | 1700 | 19     |
12  | 1677 | -23    |
13  | 1697 | 20     |
14  | 1707 | 10     |
15  | 1680 | -27    |
16  | 1651 | -29    |
17  | 1671 | 20     |
18  | 1691 | 20     |

In game 2 our fictional player scored 32 points (winning from a player 2 kyu's stronger).If the result 15 games later is not as good as that, rank will go down.
The overall rank 1651 (game 16) is based on and calculated on the results of the previous 15 games (game 1 - 15). The overall rank 1671 (game 17) is calculated on the results of the previous 15 games (game 2 - 16). The overall rank 1691 (game 18) is based the game 3 up until 17). And so on.