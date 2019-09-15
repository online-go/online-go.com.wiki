

# Policy / Guidelines

_Draft - thoughts needing firming up!_

One loose goal is for the OGS Joseki Explorer to contain _relevant and useful_ joseki.

A fear I have is that this usefulness might be diluted by sequences that were "played once by a pro or AI", or are "interesting for some reason" rather than being truly established as "joseki" in the sense of "sequences of play that are credibly established to be among the best that you can do"  (quote from the [Charter](https://github.com/online-go/online-go.com/wiki/OGS-Joseki-Explorer#charter)).

The "Joseki Explorer" loses some value if it has too much in it!   

It should be a filter through which only "the best" are seen, to save the user from having to do the filtering themselves.

So a guideline would be to err on the side of including positions and sequences only where this credibility is established.

However, we should not be too didactic about this.   If a sequence or position is useful to document for analysis and awareness, then we should do that.   In borderline or outlying cases, suitable descriptive text is important.

## "Direction" of joseki - mirroring and reflection

Please follow the principle: **all variations must go down and to the right**

## Sources


_(Details tbd: Something about what level of source we expect, and whether every position has to have one)_

Please do have a source.

## Ladders

I can't tell you how many times I've read on Josekipedia "this position requires the ladder" and been stuck on trying to figure out "what ladder??".    

It would be nice if we can help the reader a bit with this!   

Maybe mark the points where stones are going to be played that make the ladder or something?

# How to Create & Edit

TL;DR:

* Enter the new sequence in Explore mode
* Click Save to enter Edit mode
* Enter the relevant details
   * Type in a description
   * Choose position type, tags and variation label
* Click Save to save the new sequence

## Options for entering

### Position Description Markup

The "Position Description" is rendered using "[Markdown](https://www.markdownguide.org/cheat-sheet/)".

This allows you to do simple formatting such as headers, italics etc.  

There are also some "special joseki" markups...

#### Labelling a position on the board

`<X:K17>`

#### Linking to another position

`<Position:222>`

At the moment this just renders a labelled link, but ultimately it should show a thumbnail of the referenced position.

### Variation label and meaning of

The intention of the numeric "variation label" is as an initial guide about what's likely to be the best move.

All other things being equal, '1' would be most likely to be the best move.

This usually means it's the most commonly played at present.

### Position "type" and meaning of

Josekipedia's [definition of position types](http://josekipedia.com/info/contributing.php) has stood the test of time, and seems workable for us to use:

IDEAL:   A correct move. This is a perfect move that cannot be shown as inferior to another choice. Of course, multiple Ideal choices often exist for each position. A series of Ideal moves forms a joseki.

GOOD: A move that is almost perfect, but can be shown to be slightly inferior to the Ideal choice. This move may be played if outside circumstances (like a big wall) dictate an unconventional approach. Or possibly it's a way to avoid complications while only sacrificing a small advantage. A Good move cannot be part of a joseki.

TRICK: A trick play is a move that challenges an opponent to find a non-obvious refutation. Should they fail to do so, they will often incur a large disadvantage. With the correct response, the position typically ends slightly unfavorably for the side that attempted the trick, although this is not always the case.

QUESTION:  This position is worthy of discussion, there are questions about it.  It may be removed if the discussion concludes it does not fit into one of the other categories.

MISTAKE: A move that is certainly incorrect. Ranges from a little bad to completely horrible.

## Tags and use and meaning of

_(tbd.  Please put the "Joseki: Position Is Settled" tag on the final position of a joseki sequence)_

## Sources and expected level of

_(tbd. We need details about what to do about traditional and recent pro game sources)_