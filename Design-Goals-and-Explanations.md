# Design Goals

As any seasoned Monster Train player will tell you, Umbra as a whole is not quite up to par with the other clans.  This is especially true in the post-DLC, Covenant 25, 100+ shards meta.  In general, this is a result of three problems with the design of the clan.

1. Morsel scaling is very slow compared to other forms of scaling.

2. Single large units, even with multistrike, struggle with the wider waves in the late game.

3. Morsel survivability is lowered due to more sweepers and spikes at higher waves and higher shards.

Historically, attempts were made to address the relative weakness of Umbra by buffing champions, units, and spells.  However, these changes struggled to make the clan feel better to play because they did not address the fundamental design issues.  Shiny Shoe did understand this by the time the DLC was released - Morselmade is a direct response to those issues.  That said, in the absence of a balance patch post-DLC, fixes to other units were not implemented.  Thus, the purpose of Project Umbra is to attempt to enact some changes to the clan to address those issues.

There were three main design goals I had in mind when designing this mod:

1. Retain the original design flavor and function of existing cards as much as possible.

2. Improve the lackluster feel of Umbra units and make Umbra banners feel like like a punish.

3. Buff morsel accessability and survivability.

To accomplish the third goal, I have introduced a new mechanic and keyword: **Tiny**.

I wanted a way for morsels to be less impacted by sweepers and spikes.  However, I didn't want this to interfere with one of the more overlooked functions of morsels: chump blocking.  That meant that options such as Damage Shield and Stealth were out.  What I settled on was giving morsels a more limited form of stealth that only protected them if they were behind a larger unit.  They can still be used for chump blocking and will still die, but as long as a non-morsel unit is in front of them they will not be attacked.  Attacking morsels *are* still vulnerable to spikes.  I think this is a fair trade-off, especially in concert with some buffs to availability.

As a final note - I am not making a huge effort to make this mod compatible with other balance mods such as Unofficial Balance Patch, awesome as they are.  As such, I do not recommend using UBP and Project Umbra at the same time.  Sorry Dusk!  There's not a good way to ensure there aren't conflicts.  That said, if there are particular things regarding mod compatibility that you'd like me to address, please submit an issue.  I *will* make an effort when it's possible to do so, and enacted two such compatibilty considerations already:

- The code for adding icons to the text atlas is specifically written to avoid conflicts with other people using the same code.  Feel free to copy this code and use it in your own mods!

- The code for adding the Tiny status to morsels specifically looks over all loaded units to find ones with the "SubtypesData_Snack" subtype.  This *should* work, but let me know if it doesn't.  I may need to play with the timing.

# Champions

## Penumbra

Monstrous Penumbra is a very awkward path that exemplifies the main issues with the design of Umbra units.  In particular, in the post-DLC balance even 170 damage is not enough to go through even one upgrades heavy in the late game.

The changes I've made to Monstrous emphasive the single large unit aspect of the clan.  It gains slightly less attack per level when played but balances that with much needed health.  Furthermore, the unit costs a static 5 capacity, preventing the absolute need to have a way to expand a floor at Monstrous III.  I liked the idea of a unit that grew over time, and as such it's a bit of a fire-and-forget champion.  In general Monstrous at all levels will end up with slightly more attack than before, and combines with other paths nicer.

Glutton Penumbra accentuates another problem with the Umbra design - morsel scaling is slow.  This champion has been buffed several times since its inception, but the problems related to slow scaling were never quite fixed, and post-DLC were made even more severe.

I don't think it's particularly innovative not creative to make Glutton similar to Morselmade, but I do think it's the right choice to emphasize a path that is focused on eating morsels.  In essence this unit becomes a slightly stronger Morselmade (but also see changes to that unit).  Additionally, where Architect gains attack and Monstrous gains both attack and health, I decided to remove the Lifesteal and instead give Glutton additional health.  This lets it act as a tank for other units, and fits the imagery of a large gorger a little bit better in my opinion.

Architect Penumbra is generally regarded as the best of the three paths, and as such I haven't made any changes to it at this time.  If it needs any further adjustment I have some ideas, but I would like to see how it performs in relation to (and in concert with) the other paths.


## Primordium

At this time, I have not made any changes to Primordium.  I feel that Aggressive and Superfood are both balanced and performant, especially compared to Stalwart.

Stalwart Primordium could potentially use a slight rebalance.  In the early game it gives less overall stats than the other options.  Stalwart III is superfluous; combats do not last long enough to take advantage of the large amount of Buffet and is weaker than the other options.  This is something that I am in "wait and see" mode with, and I do have a few ideas on paper about how to make later levels more in line with the other paths.  That said, I think that Aggressive and Superfood are on the high end of unit strength, and hesitate to buff Primordium even more.

# Units

## Alloyed Construct

Aside from Morselmade, probably the strongest Umbra unit in the base game.  The only change I've made here is to lower the cost to 1.  Fuel makes this card *very* dependant on draw order, and I don't feel that it's fair for this to cost 2 ember *and* inactive for at least a turn.

## Crucible Collector

This unit took a big hit post-DLC, since Lifesteal doesn't matter when you're taking enough damage in a round to kill it.  Since both Crucible units needed buffing, this one got to be the more offensively minded of the two.  Trample makes this a little more serviceable in the early game, and not entirely useless if you are buffing it.  I think the major buff to this unit is the infusion, which now allows you to stack Lifesteal via Gorging.  This may need further buffs, but I'd like to see where it ends up first.

## Crucible Warden

Where Collector gets offensive buffs, Warden gets some defensive ones.  I wanted Warden to do something more active defensively than just block.  After many iterations I settled on Daze to the front unit on Gorge.  You can potentially remove a unit for multiple floors if you can generate enough morsels, but won't be obscene into bosses.  The infusion (Gorge: DS 1) allows a lot of survivability for a front-line unit.  Where Collector may need some buffs, Warden may need to be brought down a little.

## Ember Forge

This is the unit that changed the most in this mod.  I liked the idea of the forge being a more utile tank, but the vanilla design did not work.  This was the first unit I had a design for, and the one that kicked off the mod.  Stylistically, I like the idea of throwing morsels into the forge, making it get hotter and hotter and releasing energy.  Spikes lets Ember Forge work as a pseudo-backline clear if you can give it enough morsels, and moving the ember gain effect to Gorging feels very in line with what I'm trying to do with the clan.

## Morselmade

The only change I've made to this unit is to start it at zero attack; you'll want immediate morsels to start the scaling.  I'm open to removing the bonus stat gains, but it's a rare unit and this unit was clearly designed to handle most of the issues inherent to Umbra.

## Morselmaker

I think this unit is a little underrated, but I did reduce it's cost to 1 and attack to 0.  That said, with all the other unit buffs I anticipate this unit being indirectly buffed.  Gorge triggers will hopefully be more valuable, and this unit is designed to make them happen consistently.

## Morselmaster

Morselmaster also gets it's attack reduced since it's essentially Umbra's version of a Channeller or Totem.  Similar to Morselmaker, Gorge triggers should be more valuable, so hopefully this unit will get indirectly more useful.  I will be waiting to see if any adjustments need to be made.

## Overgorger

Nothing particularly exciting here, but I did give it a health bump in accordance with the increased damage coming in post-DLC.

## Shadoweater

Unfortunately, my plans for this unit did not work out.  I love the idea of it being an indirect sweeper.  I think it struggles late game, although with Tiny it should be a little more useful in that role.

## Shadowsiege

I strongly disliked the design of this card, doubly so because it is rare.  I moved the ember cost into emberdrain, balanced out the attack and health, and reduced it to 5 capacity.  This big change to this unit though is the Gorge effect.  I really wanted a unit that rewarded increasing capacity, and this effect keeps Shadowsiege feeling like a monster without being silly or overpowered.  I'm very much looking forward to some Holdover Crucible Extension nonsense.

# Spells

## Shadesplitter

Reduced the cost to zero.  Paying for Shadesplitter punishes the player twice - once for the randomness and once for the slowness.  Changing this to zero emphasizes that you'll be wanting to Gorge on morsels.

## Plink

A rare example of an Umbra card that actually improved into the DLC due to the temple upgrades.  Even so, I've buffed the damage to 2 so that it has more utility against early game backliners.  This is explicitly to improve morsel generation.

## Antumbra Assault

Boosted the damage to 5 so that it is in line with other damage commons.

## Cave-In

In contention for perhaps the worst card in the game.  Descending is generally weaker than ascending, and overstacking your floors is anathema to Umbra's design.  Overstacking enemy floors is even more horrendous.

Keeping the design of this card was difficult, and to be honest I'm not sure succeeded.  I wanted the idea of spending capacity - it's a resource and Engine Upgrade already does it.  Unfortunately I struggled with getting the original design working, which was -1 capacity and Daze 2.  The issue is that I wasn't able to make the whole card stop if there wasn't enough capacity.  This has to do with the way CardEffects are processed.  It would be possible to code new CardEffects for AddStatusEffect and Bump that take those into account, but it's a lot of effort for one card.  In the end I went with -2 capacity to close off Gorging faster, since you can slap Holdover on this to some effect.

I'm not particularly happy with this design, and there were other designs I was looking into.  Unfortunately perfection is the enemy of progress, and I wanted to get this out.

## Forever Consumed

Added Attuned; it's not a terrible card but this makes it more in line with other large front-line damaging spells.

## Mine Collapse

Boosted the damage to 5X so that it is in line with other single-target damage commons.

## Perils of Production

The hot take change of the mod.  This was okay pre-DLC when you could only give it Holdover, but Spellchain made this card too overpowered.  You now have to pay a cost of some kind for running the full Emberdrain package, either in losing card draw or having less ember.  Of all the clans, Umbra has the most answers for dealing with this anyway.  My hope is this makes some of them more interesting to take.

## Prism Retrieval

The times when this card is useful are far outweighed by the times it doesn't do anything at all.  It no longer boosts attack, but reduces capacity.  This makes it a lot more interesting to slap Intrinsic on, particularly when running multiple banner units.  It also keeps the theme of Umbra capacity shenanigans.

## Umbra Stone

Another very basic change, reduced the cost to 1 to bring it in line with other tomes and encourage single-unit play.  Trample is not as strong as it seems due to high health frontline tanks post-DLC and slow Umbra scaling.

# Artifacts & Upgrades

## Largestone

Some of you may not know this, but the major upgrades in the Merchants of Steel are associated with the four non-Stygian base clans.  Poor Largestone gets a lot of flak, and while I think some of it is undeserved I do think it needed a bump.  It now gives Trample.  This isn't as overpowered as it seems - you still need a lot of damage to get through even single upgraded heavies, let alone doubles.  My hope is that it opens up some interesting gameplay.

## Shieldstone

In contrast to Largestone, I did not change this one.  Why?  I don't think Damage Shield 3 is bad, and Crucible Warden now gives a Gorge: Damage Shield 1 effect.  That said, I wouldn't be opposed to making it a Gorge effect (but not Damage Shield).  I just don't think it's really needed.

## Commemorative Spike

Adding a morsel to the floor sounds good in theory, but is actually bad in practice.  If you're using 5 capacity worth of units, blocking that just sucks.  I think making morsels last longer is an interesting effect that you actually have to think about taking, similar in some respects to Combustible Wax.  It enables decks with less morsel generation to take advantage of Gorging more effectively, but may end up clogging floors and decks if you're not careful.

## Teeth of Gold

Not a very useful artifact in vanilla.  I really wanted this to generate gold, but decided that was too powerful and stepped on Melting's toes too much.  Instead it gives a little extra boost to units that eat a morsel (note: all units, not just Gorgers).  I like the idea of making morsels a little more useful to non-Umbra units.