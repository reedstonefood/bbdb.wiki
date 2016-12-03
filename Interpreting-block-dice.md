The purpose of this page is to explain...
- what is and is not capturable regarding blocks
- how BBDB will improve on BBM in this regard

*Please note that not everything in this page has been implemented up to now - but it will give you the general idea of what I was planning to do*

What information are we trying to capture from a block?
Here is the aspirational list in the order that they are covered below. I don't think all are entirely possible.
- Who is doing the block
- Block dice rolled
- Block dice chosen
- Type of block (frenzy, multiple block, ball & chain, normal block etc.) (new for BBDB)
- The odds of a turnover occurring (new for BBDB)
- The outcome of the block (BBM offers a tick, cross or blank, BBDB will offer a longer list of outcomes)
- Who is being blocked (new for BBDB)
- The odds of the block being a success (as defined by the other player being on his backside without it being a turnover, or the Ball is Stripped) (new for BBDB)
- Who gets to choose the block dice, eg is it 2 dice for or 2 dice against (new for BBDB)
- Was the block re-rolled / is this block a re-roll (new for BBDB) (this is comparatively easy and won't be covered in this thread)

OK, so all I have to work on is what the log file outputs. In the example of player X blocking player Y, this consists of...

    1) [Optional] player X uses skill Z
    2) Player X rolls block dice
    3) [Attacker Down] - [Defender Stumbles] (for example)
    4) [Optional] player X uses skill Z (for example, Block)
    5) Player X chooses [Defender Stumbles]
    6) [Optional] Player Y uses skill Z (for example, Dodge)
    After that there's a number of things that could happen. We will call these post-block rolls and will cover them in a later post.



Easy ones first... lines 2 and 5 tell us who is doing the blocking, what block dice are rolled and which block dice is chosen.
Line 1 reveals if a special sort of block is being used, if it is not there then it is a normal block. So there's 4 things captured already and with storing the sort of block we have already gained some functionality over BBM.

Next up, the chance of a turnover. I know who player X is, and I have his skills stored elsewhere. Therefore I think this is straightforward - it's the chance of rolling all Attacker Downs or Both Downs, or if the player has block/wrestle, it's the chance of rolling all Attacker Downs. Does this sound correct? I don't think any of the defender's skills can change this, unless player Y has wrestle and player X has neither block or wrestle, in which case if the defender chooses to use it then Both Down is not a turnover. However I think it is reasonable to ignore this case - the attacker has lost the block and the turnover is entirely in the hands of the other player.

Now, the outcome of a block. This is derivable by the post-block rolls. I will come to this in a later post.

Next up, things get tricky. Who is being blocked? If you look at my log file extract above, you can see we don't always know who is being blocked... we only do if any of the following happen.
- They use a block-related skill (dodge/fend/any others?)
- They have to take a post-block roll (eg an armour roll)
- The blocker has frenzy, first block is a push (doesn't reveal who is being blocked) but the second reveals who is pushed, we can then put that player against the first block.

OK, so we can log the blocked player where we can, but we aren't always going to be able to. So I can't, for example, report on how many times a player has been blocked.

This has implications for calculating the odds of the block being a success. Specifically, if the defender has dodge and the attacker does not have tackle, this modifies the chance of success, but if we don't know if the defender has dodge then we can't take this into account. There are some things we can do to try and get around this.
- If the attacker has tackle, it doesn't matter if the defender has dodge.
- Look at the number of players on the defending team with dodge. Use this in the odds calculation, eg if 50% of the team have dodge, make the odds be half way between (odds if player has dodge) and (odds if player does not have dodge).
- Go a step further and how many players who are still on the pitch have dodge and use that in the calculation.
Points 2 and 3 are quite complicated and will have to wait for a later release. I may implement a simpler race-based solution for now, eg if team is amazon, then they have dodge, if team is elf, 50% chance of dodge, else defender doesn't have dodge.

Now it's who gets to choose the block dice, eg is it 2 dice for or 2 dice against? Curiously the log doesn't tell us this. So it'll be a case of deriving it where possible from supporting information. For example if there's a red skull and a defender down but the red skull is chosen, we can assume it was a 2d against block (exception - if the block happened as time ran out and the game picked one at random - I think I can capture this scenario??). Or if a ST3 player (without block) is attacking a ST5 player, maybe that's 2D against?

For all these cases where we can only make educated guesses about the information, the fact that we are guessing it will be stored as well.


----
# Calculating overall chance of success

let me take you for a walk down [Logic Lane](https://en.wikipedia.org/wiki/Logic_Lane)...

At the first half of the street we have skill rerolls - things like Dodge, Sure Feet etc. When a coach rolls for one of these - and the player hasn't used the skill already, he gets two chances at it (we have to ignore Tackle here tbh unless the logs make clear that's what was being used), and the second chance is completely free of charge. So when Rav rolls for a GFI with his bull centaur who has Sure Feet, BBM says it was a 1 in 6 chance of failure. However we know, because of that skill, it's actually a 1 in 36 chance of failure (ie a double 1). So how to we model this? Well, it's exactly as you say. We have a roll success chance - which is usually straightforward to calculate, and then we have the concept of an "event" that takes things like this into consideration. One "event" can have multiple actual dice rolls, in this case the event was "a player tried to go for it" and it can consist of one or two actual rolls. Another place where I am planning on implementing this event concept is when trying to injure a player. It usually involves an armour roll and, if that passes, a casualty roll. However working out the chance of injuring/KO'ing is non-trivial, largely because of mighty blow, which can only impact on one of those two rolls. It's nice enough analysing the two things separately but combining them will lead to more reflective/better stats.

Now we get to the second half of Logic Lane, it's a bit darker and murkier, this is where team re-rolls live, as in your example. Now sure, in your case a re-roll was used and a success was had. However, there was a cost to this, a limited resource (a team re-roll) was used. One possibility is to treat every roll that does not have a skill re-roll as an "event" to model that there is an extra re-roll available (until it has been used for that turn, of course). However I don't think this is really fair as a carte blanche, when there are so many exceptions to the implicit rule here, that a team will use a re-roll if it fails any roll. For example, someone with Loner, my ogre team (which often has 6 really stupid rolls a turn, if one fails I usually shrug my shoulders and move on). If I failed the first 3 boneheads, and didn't re-roll them despite having a team re-roll, (1/6) * (1/6) * (1/6) is a lot closer to representing the bad luck I have had than if we assume I could've used the reroll at any time, which would give (1/36) * (1/36) * (1/36). Perhaps however, there is scope for applying this rule to any rolls which, if failed, would result in a turnover? This in turn has an assumption behind it that a player will do the least risky moves first and save their rerolls for the important things. Whilst this is sound Blood Bowl play, it's not what everyone does.

So basically, I've reached a firm conclusion on how to deal with skill re-rolls, but not team re-rolls.