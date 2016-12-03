### Known issues with dice analysis

With BBDB, the [[bar was set high|Dice-analysis]] with regards to the end-goal of interpreting the dice. It's a lofty goal and requires much testing to get there. So, it was released with imperfect dice interpretation included, with the aim of improving it & adding things in as development continues, and also with the idea that some incomplete statistics would be better than none at all.

Therefore, this page lists things which aren't working at all, or aren't working correctly, to inform users/developers.

### Rolls that aren't being picked up at all

- Casualty rolls (ie badly hurt, miss next game etc.)
- Bribes
- Kickoff rolls
- Dice bounces - but I intend to not capture these, I don't see the value in them
- Lightening bolts / fireballs from wizards
- Landings from throw team-mates

### Non-roll events I intend to add to the log

- touchdown
- touchback (not sure if this is possible)
- end of turn (together with calculated turn number; I can only guess at it and it will get screwed up if clock gets put back/forward a turn or if a player does nothing)
- end of game
- Player has used a team re-roll and how many are left

### Things yet to implement properly

- Working out the right numbers for armour breaks & injuries (inc. modifiers)
- If player has taken root, he cannot follow up blocks
- Grab
- Non block armour blocks need to be split up
- Differentiate passes/catches/interceptions between the ball & a bomb
- Frenzy blocks should show that follow-up was obligatory (except when it's not)
- Loner... I tried but it's gone a bit weird
- I think negative dice roll modifiers are being applied as positive ones, doh
- Star players, mercenaries
- It assumes players' stats and skills are as they are now, not as they were at of the time of the match
- Noting when a skill re-roll is used up, ie the dodge skill can only be used once per turn per player
- The number at the left of the log will be the event number, not the roll number, eg a roll & its re-roll are one event
- Some passing rolls are not being picked up - but others are.