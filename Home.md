## What is MicroSim? ##

**MicroSim** is a micro-economic modelling program. It takes the ideas of SimX&mdash;essentially a *macro*-economic modelling system built around the sectoral analytic approach of MMT (Modern Modern Theory)&mdash; and extends them into a dynamic *micro*-economic system of interacting economic agents.

### Motivation, History and Purpose ###

**Modern Money Theory** (AKA *MMT*, AKA *Modern Monetary Theory*) is a powerful tool for describing what goes on in a sovereign economy at the macro level. It does this by regarding the economy as consisting of a number of sectors that are financially disjoint. Each sector maintains a *balance*, which may be positive or negative, and which is determined by *flows* of funds into and out of the sector.

Although simple, the MMT perspective highlights a number of aspects of sovereign economies that are poorly understood by commentators, policy makers, and (even) many economists. Some of its most important conclusions are:

1. Government expenditure pays for taxation, not the other way around.
2. A sovereign nation cannot become bankrupt in its own currency.
3. The so-called 'National Debt' is not a liability in the sense of being a burden on current or future generations.

MMT also has some striking political implications. For example, it is easy to show that 'austerity' is precisely the wrong way to deal with a recession. Further, MMT fails to show any direct link between government spending and [[inflation|Inflation]]&mdash;rather, it suggests that the limit to non-inflationary spending is primarily determined by the productive capacity of the economy.

Some time ago (2016) I wrote a computer program that modelled the structure of a sovereign economy as seen from an MMT perspective (the program was called *SimX*), and used the model to explore how a sovereign economy would behave under various conditions. The results were documented in my paper [Comprehensible Economics](https://github.com/Obson/SimX/blob/master/comprehensible-macro-economics-2017-1.pdf).

However, it was evident that while MMT was a powerful tool in the description and analysis of an economy at the macro level, it had little to say at the micro level. More specifically, it was concerned with the question of wealth creation, but not with wealth distribution.

Now, there is little point in producing vast wealth if it only accrues to the already wealthy, and the huge disparities in wealth that are the norm in many advanced capitalist democracies are seen by many people, including the writer, as an absurdity, or even an obscenity. Accordingly, I decided to take the principles of MMT and to incorporate them into an otherwise 'value-free' economic model that would function at a much more micro level. In other words, rather than simply representing interactions (flows) between sectors, it would represent the individual agents that make up those sectors, and the interactions between them. I hoped that by doing this it might be possible to explore some of the drivers and causes of inequality, and perhaps even to get some ideas as to how it might be reduced. 

The following table shows how the two approaches relate.

<table border="0" cellspacing="20">
<tr><td><b>SimX</b></td><td><b>MicroSim</b></td></tr>
<tr><td>Government sector</td><td>The Government</td></tr>
<tr><td>Producers sector</td><td>Individual firms</td></tr>
<tr><td>Households sector</td><td>Individual workers</td></tr>
<tr><td>-</td><td>Banks</td></tr>
<table>

*Note that for the sake of simplicity SimX did not model banking or foreign trade. In its current form MicroSim doesn't attempt to deal with foreign trade either (though I hope to add it later), but it does allow for banking.*