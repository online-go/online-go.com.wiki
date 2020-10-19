# The OGS ranking system

Often your rank goes down after you have won a few games and vice versa. This is confusing and feels illogical. This is cause by the OGS ranking system which is based on a 15 game sliding window. This sliding window only takes into account the regular board size (9x9, 13x13 and 19x19). Other board sizes, such as 25x25, 15x15, 12x7, etc., are not used in calculating your rank. All types of games (blitz, normal and correspondence are included in calculating your rank.

## What is a 15 game sliding window?
The calculation of your rank is based on the last 15 games you played on a regular board. When you finish your 16th game, the first game used in calculation your previous rank falls out of the window and is replaced by the result of your 16th game. If that first game was a good result for you (winning of a higher ranked player) and it is replaced by a less good result in your 16th game (winning, losing to an equal or lower strength opponent), your rank will drop. The opposite is also true.

## 
