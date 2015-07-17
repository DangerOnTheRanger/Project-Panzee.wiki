# Overview

* Decided to go with a turn-based tactics style of strategy game
* Tentatively decided to use the BSD license for code

# Agenda for next meeting

* Brainstorm mechanics further, brainstorm setting if time allows
* Discuss and decide upon a development workflow

# Archive

    2015-07-17 15:03:03 <arandom stormtrooper> ready to start?
    2015-07-17 15:03:35 <Gregory Stone> Yeah I'm ready
    2015-07-17 15:03:38 <Kermit Alexander II> waiting for everyone else to show up, then sure
    2015-07-17 15:03:46 <Kermit Alexander II> still waiting on grady and ben
    2015-07-17 15:04:12 <Gregory Stone> Did you ever get a hold of Alex?
    2015-07-17 15:04:27 <Kermit Alexander II> hasn't been on steam, didn't answer his phone
    2015-07-17 15:04:37 <Kermit Alexander II> going to try again after this meeting
    2015-07-17 15:05:35 <Kermit Alexander II> wonder where grady is
    2015-07-17 15:09:27 <Gregory Stone> Do we know for sure Grady was gonna be here?
    2015-07-17 15:09:38 <Kermit Alexander II> well, not for sure
    2015-07-17 15:09:46 <Kermit Alexander II> but I didn't hear him say he wasn't going to be here
    2015-07-17 15:10:10 <Gregory Stone> Yeah it sounded like he was gonna be here, maybe something came up?
    2015-07-17 15:10:47 <Kermit Alexander II> possibly, yeah
    2015-07-17 15:11:16 <Kermit Alexander II> well, I suppose we could start without the either of 'em
    2015-07-17 15:11:23 <Kermit Alexander II> it's been 10 minutes
    2015-07-17 15:12:01 <arandom stormtrooper> ben did know the time right?
    2015-07-17 15:12:09 <Kermit Alexander II> yeah, I told him
    2015-07-17 15:12:16 <Gregory Stone> Where do I put pyglet once I have downloaded it?
    2015-07-17 15:12:18 <Kermit Alexander II> 3 tdoay
    2015-07-17 15:12:45 <Kermit Alexander II> fire up a command-line, change directories to where you extracted pyglet, and then run "python setup.py install"
    2015-07-17 15:14:23 <Kermit Alexander II> though how about we handle the agenda first, then I can help out with installing stuff?
    2015-07-17 15:14:48 <Gregory Stone> Sure, I just thought I'd ask why we were waiting with nothing to do.
    2015-07-17 15:14:53 <arandom stormtrooper> sounds good
    2015-07-17 15:15:08 <arandom stormtrooper> lookwho showed up
    2015-07-17 15:15:08 <Kermit Alexander II> so, first item then, brainstorming
    2015-07-17 15:15:17 <arandom stormtrooper> nvm hes gone
    2015-07-17 15:15:53 <arandom stormtrooper> major keeps popping onto the list
    2015-07-17 15:15:57 <Kermit Alexander II> huh.
    2015-07-17 15:16:09 <arandom stormtrooper> well brainstorming 
    2015-07-17 15:16:21 <Kermit Alexander II> so yeah, anyone think up of anything?
    2015-07-17 15:16:32 <Gregory Stone> Do we want to have one person present an idea, then discuss it, then move on to the next idea?
    2015-07-17 15:16:41 <Kermit Alexander II> sounds like a good setup to me
    2015-07-17 15:16:54 <arandom stormtrooper> greg you can go first
    2015-07-17 15:17:52 <Gregory Stone> I'm still formulating my thoughts, you go ahead.
    2015-07-17 15:18:29 <arandom stormtrooper> I still thinking abiut how to put it in to wrods
    2015-07-17 15:18:36 <arandom stormtrooper> words*
    2015-07-17 15:18:47 <Kermit Alexander II> well, I got a quick one then
    2015-07-17 15:19:10 <Kermit Alexander II> imagine if action points and health was rolled into a single meter
    2015-07-17 15:19:36 <arandom stormtrooper> so a hurt unit could stand still to heal?
    2015-07-17 15:19:46 <Kermit Alexander II> running out of this meter for any reason kills the unit, while any action - moving, attacking, etc. - removes meter
    2015-07-17 15:19:50 <Kermit Alexander II> yeah
    2015-07-17 15:20:04 <Kermit Alexander II> the way I saw it, every unit would build up a bit of this meter every turn
    2015-07-17 15:20:28 <arandom stormtrooper> sounds good to me
    2015-07-17 15:20:38 <Gregory Stone> Sounds great
    2015-07-17 15:21:18 <arandom stormtrooper> I think so unit should have different rates of filling the meter
    2015-07-17 15:21:30 <Kermit Alexander II> yeah, I like that
    2015-07-17 15:22:20 <Gregory Stone> If we did this "Tanky" units would probably require some sort of damage resistance, because you can't just give them high health.
    2015-07-17 15:22:36 <arandom stormtrooper> sounds good
    2015-07-17 15:22:50 <Kermit Alexander II> otherwise they could move around a lot and stuff, yep
    2015-07-17 15:23:50 <arandom stormtrooper> if we make more then just combat then there should be things like food for your army and if you run out your units regen slower or not at all
    2015-07-17 15:24:16 <Major Chaos_> Sorry I was, busy.
    2015-07-17 15:24:22 <Kermit Alexander II> no biggie
    2015-07-17 15:24:27 <Gregory Stone> Welcome
    2015-07-17 15:24:44 <Kermit Alexander II> that's another thing I wanted to talk about - do we want to make a TBS/4X game in the vein of civ, or more of a turn-based tactics game 
    2015-07-17 15:25:13 <Kermit Alexander II> cause a lot of the games I recall us using for reference are turn-based tactics
    2015-07-17 15:25:23 <Gregory Stone> I personally am not a fan of 4X games, just gotta throw that out. I think the genre is really saturated.
    2015-07-17 15:25:26 <Kermit Alexander II> or at least, the ones we brought up when discussing TBS
    2015-07-17 15:26:55 <Kermit Alexander II> honestly I'm more a fan of turn-based tactics stuff compare to TBS proper
    2015-07-17 15:33:41 <arandom stormtrooper> you could have a money system were the better units cost more
    2015-07-17 15:34:10 <Gregory Stone> That sort of thing is overused.
    2015-07-17 15:34:51 <Kermit Alexander II> woah, let's back up a talk about one idea at a time
    2015-07-17 15:35:00 <Gregory Stone> ^
    2015-07-17 15:35:44 <Kermit Alexander II> greg posted first, so let's go with that
    2015-07-17 15:36:41 <Kermit Alexander II> so, a draft system?
    2015-07-17 15:37:12 <Gregory Stone> Yeah, that way the same groups of units can't be picked every game, so it would mix things up.
    2015-07-17 15:38:01 <Kermit Alexander II> that would require both teams having access to the same units, no?
    2015-07-17 15:38:02 <Major Chaos_> So like pocket tanks?
    2015-07-17 15:38:50 <Gregory Stone> Yeah, both teams would have access to the same units, unless you had each unit behave slightly differently when controlled by one faction or another.
    2015-07-17 15:39:02 <Major Chaos_> It would be hard to get lore to go with that.
    2015-07-17 15:39:02 <Kermit Alexander II> wasn't asymmetrical gameplay a requirement?
    2015-07-17 15:39:11 <Kermit Alexander II> or maybe I'm remembering wrong
    2015-07-17 15:39:32 <Gregory Stone> I don't think it was  requirement, but maybe I forgot.
    2015-07-17 15:39:35 <arandom stormtrooper> that was for the rougelike game
    2015-07-17 15:39:42 <Kermit Alexander II> ah, okay
    2015-07-17 15:39:48 <Major Chaos_> I have to leave, good luck.
    2015-07-17 15:39:54 <Kermit Alexander II> later
    2015-07-17 15:39:56 <Gregory Stone> Bye Grady
    2015-07-17 15:40:31 <arandom stormtrooper> maybe the world could be full of mercs and each faction just buys there army before a fight
    2015-07-17 15:40:35 <arandom stormtrooper> and bye
    2015-07-17 15:40:38 <Kermit Alexander II> so tf2, then
    2015-07-17 15:40:50 <Kermit Alexander II> it could work, in all seriousness
    2015-07-17 15:41:12 <Kermit Alexander II> thinking about teams raises another question - do we want to go single-player only, multiplayer only, or both
    2015-07-17 15:41:30 <arandom stormtrooper> both would be very nice
    2015-07-17 15:42:42 <Gregory Stone> If we wanted it to be asymmetrical we could have each player randomly givin a faction, and the drafted units would behave slightly different for each faction. For example a ranged unit may have it's health/ap slightly buffed by one faction, or be given better melee damage by different faction.
    2015-07-17 15:43:08 <Gregory Stone> And I think we can try both, but we should definitely prioritize multiplayer.
    2015-07-17 15:43:23 <Kermit Alexander II> did you have a mechanic earlier, jackson?
    2015-07-17 15:43:29 <Kermit Alexander II> don't think we ended up discussing it
    2015-07-17 15:44:40 <arandom stormtrooper> it was a version of the draft idea where each faction could buy units with a limited pool of funds 
    2015-07-17 15:45:49 <Gregory Stone> So if one person wasted their money on early picks the other player could pick with impunity?
    2015-07-17 15:46:03 <Gregory Stone> Because that sounds super cool.
    2015-07-17 15:46:07 <arandom stormtrooper> something like that
    2015-07-17 15:46:26 <Kermit Alexander II> that'd be neat
    2015-07-17 15:46:37 <Gregory Stone> I like it a lot.
    2015-07-17 15:46:55 <arandom stormtrooper> or you could have a army of grunts swarming a base defended by a squad of elite heros
    2015-07-17 15:47:04 <Kermit Alexander II> so in that scenario, would each player see what the other picked?
    2015-07-17 15:47:13 <Kermit Alexander II> or just that they used X sum of money
    2015-07-17 15:47:19 <Gregory Stone> We could do it either way
    2015-07-17 15:47:40 <arandom stormtrooper> maybe one faction could hide there picks
    2015-07-17 15:48:02 <Gregory Stone> I feel like you would probably have to know if you were picking from the same limited pool of mercs or whatever.
    2015-07-17 15:48:42 <Kermit Alexander II> personally I would prefer different factions with differen pools
    2015-07-17 15:48:52 <Gregory Stone> Maybe if we allowed a pick and also a strike to remove a character you could hide information.
    2015-07-17 15:48:53 <Kermit Alexander II> of units to pick from, that is
    2015-07-17 15:49:13 <Kermit Alexander II> pick and strike like smash bros stage selection
    2015-07-17 15:49:16 <Kermit Alexander II> could be interesting
    2015-07-17 15:49:41 <Gregory Stone> That is fine, but with something like that it seems you could simply get the best possible team every time guaranteed.
    2015-07-17 15:49:54 <Kermit Alexander II> with something like what?
    2015-07-17 15:50:18 <Gregory Stone> Where each faction picks from their own set of units.
    2015-07-17 15:50:26 <Kermit Alexander II> oh
    2015-07-17 15:51:06 <Kermit Alexander II> possibly, yeah
    2015-07-17 15:51:35 <arandom stormtrooper> each fac could have a small group to pick from but not a whole army
    2015-07-17 15:52:17 <Kermit Alexander II> again, I think we have to decide between turn-based tactics and turn-based strategy
    2015-07-17 15:52:48 <Gregory Stone> To expand on/clarify what Jackson is thinking, we could do the draft, but then have each player pick from their own factions personal units.
    2015-07-17 15:53:48 <Kermit Alexander II> that could work
    2015-07-17 15:54:46 <Kermit Alexander II> though I'd like us to make a distinction on whether we want to go with turn-based tactics or strategy
    2015-07-17 15:55:04 <Gregory Stone> Will you clarify the difference for me please.
    2015-07-17 15:55:31 <arandom stormtrooper> I will let Kermit do that 
    2015-07-17 15:55:53 <Kermit Alexander II> personally I'd define TBS as having more of a management slant
    2015-07-17 15:55:59 <Kermit Alexander II> i.e, civ
    2015-07-17 15:56:17 <Kermit Alexander II> not necessarily full-blown 4X, but definitely leaning towards that direction
    2015-07-17 15:56:24 <Gregory Stone> Okay than I'm leaning towards turn based tactics I guess;
    2015-07-17 15:56:36 <Kermit Alexander II> also TBS games have a lot more units and unit types to manage in general
    2015-07-17 15:57:00 <Kermit Alexander II> yeah, based on how we were talking about stuff like fire emblem and xcom, I think we already were thinking of turn-based tactics
    2015-07-17 15:58:49 <arandom stormtrooper> I think there should be a bit more then just tactics maybe you need to find funding for your troops
    2015-07-17 15:59:06 <Kermit Alexander II> maybe so, yeah
    2015-07-17 15:59:17 <Kermit Alexander II> that's why I suggested having a single meter for health and action points
    2015-07-17 15:59:27 <Kermit Alexander II> since you'd have to think about healing and stuff
    2015-07-17 16:00:46 <Kermit Alexander II> anyone else have any other mechanics ideas?
    2015-07-17 16:01:29 <arandom stormtrooper> a cool feature would be changing terain
    2015-07-17 16:02:03 <arandom stormtrooper> like some levels have a spreading fire that most units get hurt walking in
    2015-07-17 16:02:39 <Kermit Alexander II> so AoE weapons that last multiple turns
    2015-07-17 16:02:45 <Kermit Alexander II> sounds cool
    2015-07-17 16:03:19 <arandom stormtrooper> I did niot even think of that but yea 
    2015-07-17 16:03:23 <arandom stormtrooper> not*
    2015-07-17 16:04:50 <Kermit Alexander II> hmm, I can't think of any other mechanics I had prepared
    2015-07-17 16:04:55 <Kermit Alexander II> what about you guys
    2015-07-17 16:05:52 <Gregory Stone> Nope
    2015-07-17 16:06:09 <arandom stormtrooper> thats it for me
    2015-07-17 16:06:29 <arandom stormtrooper> should we talk about setting now?
    2015-07-17 16:06:38 <Kermit Alexander II> we could, yeah
    2015-07-17 16:06:46 <Kermit Alexander II> we still got about an hour left
    2015-07-17 16:07:19 <Kermit Alexander II> speaking of setting, do we want to decide now whether or not to have single-player
    2015-07-17 16:07:31 <Kermit Alexander II> because that's going to influence mechanics a little bit
    2015-07-17 16:08:07 <arandom stormtrooper> I would like it but if we did AI would need to be a thing
    2015-07-17 16:08:29 <Kermit Alexander II> AI's not too difficult
    2015-07-17 16:09:51 <arandom stormtrooper> so how hard would putting single player in be?
    2015-07-17 16:10:39 <Kermit Alexander II> depends
    2015-07-17 16:10:57 <Kermit Alexander II> to be honest, code-wise it's going to be simpler than multiplayer, all things considered
    2015-07-17 16:11:10 <arandom stormtrooper> lets do that then
    2015-07-17 16:11:19 <Kermit Alexander II> the grunt work would be in the data; levels, story, etc.
    2015-07-17 16:12:04 <Kermit Alexander II> did we lose greg
    2015-07-17 16:12:15 <arandom stormtrooper> greg calling greg
    2015-07-17 16:12:27 <arandom stormtrooper> come in greg
    2015-07-17 16:13:05 <Gregory Stone> No I'm still here, I'm just listening because I dont' have much to say.
    2015-07-17 16:13:10 <Kermit Alexander II> ah, okay
    2015-07-17 16:13:27 <Kermit Alexander II> so single-player campaign with multiplayer mode sound good?
    2015-07-17 16:14:01 <Gregory Stone> I suppose so
    2015-07-17 16:14:04 <arandom stormtrooper> yes
    2015-07-17 16:14:15 <Kermit Alexander II> any sort of concerns about single-player?
    2015-07-17 16:15:16 <arandom stormtrooper> not really if you think we can do it
    2015-07-17 16:15:29 <Kermit Alexander II> sure, I believe in you guys
    2015-07-17 16:15:39 <Kermit Alexander II> if we set a close time-limit then I might think about it
    2015-07-17 16:15:51 <Kermit Alexander II> but I think otherwise we'll be fine
    2015-07-17 16:16:41 <Gregory Stone> I personally think we should focus on the multiplayer, though we can definitely add a campaign.
    2015-07-17 16:17:10 <arandom stormtrooper> sounds fair 
    2015-07-17 16:17:27 <Kermit Alexander II> yeah, I think I agree with that
    2015-07-17 16:18:07 <Kermit Alexander II> let's see, what else was on the agenda
    2015-07-17 16:18:18 <Kermit Alexander II> we can talk about licensing real quick, I guess
    2015-07-17 16:18:32 <Gregory Stone> I know nothing about licensing
    2015-07-17 16:18:36 <arandom stormtrooper> where we going to discuss setting?
    2015-07-17 16:18:51 <Kermit Alexander II> we could discuss that first, if you guys want
    2015-07-17 16:19:07 <Kermit Alexander II> personally I don't see licensing taking more than 5-odd minutes to discuss, so we can save it for later
    2015-07-17 16:20:13 <Kermit Alexander II> so, setting
    2015-07-17 16:20:58 <arandom stormtrooper> I was thinking the knights and mages stuff is a bit over done
    2015-07-17 16:21:08 <Kermit Alexander II> probably so, yeah
    2015-07-17 16:21:18 <Gregory Stone> I don't see any point discussing setting. If we are making a mechanics focused game, the setting can be whatever we want and we don't need to decide on it until we want to.
    2015-07-17 16:21:53 <arandom stormtrooper> this will help us know what direction to go 
    2015-07-17 16:22:39 <Kermit Alexander II> greg makes a good point, though if single player is going to be an option - and/or art is something we want to make an attempt towards - it's something that's going to have to be discussed at some point
    2015-07-17 16:24:06 <arandom stormtrooper> do we do that now or later?
    2015-07-17 16:24:15 <Kermit Alexander II> we can save it for another date
    2015-07-17 16:24:31 <Kermit Alexander II> we're meeting in person in tuesday - can you guys make it?
    2015-07-17 16:24:48 <Gregory Stone> I think I can
    2015-07-17 16:25:21 <Kermit Alexander II> cool
    2015-07-17 16:25:32 <arandom stormtrooper> I think so
    2015-07-17 16:25:48 <Kermit Alexander II> alright, we can set up an agenda for that meeting
    2015-07-17 16:25:56 <Kermit Alexander II> (obviously at the end of this one, not now)
    2015-07-17 16:26:06 <Kermit Alexander II> so, back to licensing then
    2015-07-17 16:26:20 <Kermit Alexander II> the way github's set up, the code has to be open-source
    2015-07-17 16:26:27 <Kermit Alexander II> (unless we pay for a private repo)
    2015-07-17 16:26:48 <Kermit Alexander II> there's varying degrees of restrictions in the different open-source licenses though
    2015-07-17 16:27:41 <Kermit Alexander II> on one end of the spectrum you got stuff like the GPL license where it's a share-and-share-alike setup; in other words, anyone reusing GPL'ed stuff has to share their own code under the GPL as well
    2015-07-17 16:28:14 <Kermit Alexander II> on the other end, you got stuff like the BSD and MIT licenses where your code stays open-source regardless of who uses it, but people can write their own closed-source code that uses yours
    2015-07-17 16:29:14 <Gregory Stone> I'm a fan of GPL
    2015-07-17 16:29:29 <Kermit Alexander II> then you got a separate license for art and sound and stuff
    2015-07-17 16:29:38 <Kermit Alexander II> but we can just worry about that when we get any of it
    2015-07-17 16:30:23 <Kermit Alexander II> GPL is what I always used to use for my open-source stuff
    2015-07-17 16:31:29 <Kermit Alexander II> though I've noticed people are more likely to contribute to BSD/MIT-licensed stuff
    2015-07-17 16:31:53 <Gregory Stone> Why is that?
    2015-07-17 16:32:22 <Kermit Alexander II> people prefer the more lax restrictions
    2015-07-17 16:33:11 <Gregory Stone> We can do whatever you think is best Kermit, nobody else has a clue about this
    2015-07-17 16:33:47 <arandom stormtrooper> ^
    2015-07-17 16:33:58 <Kermit Alexander II> hmm
    2015-07-17 16:34:27 <Kermit Alexander II> for now, I think BSD is fine
    2015-07-17 16:34:41 <Kermit Alexander II> we can switch licenses later
    2015-07-17 16:34:56 <Kermit Alexander II> if we really feel the need and everyone who contributed agrees
    2015-07-17 16:35:13 <Kermit Alexander II> though any versions we published under the old license have to remain that way
    2015-07-17 16:35:27 <arandom stormtrooper> sounds good
    2015-07-17 16:35:42 <Kermit Alexander II> well, that's licensing then
    2015-07-17 16:36:02 <Kermit Alexander II> workflow was the other big topic, I think
    2015-07-17 16:36:13 <arandom stormtrooper> yea
    2015-07-17 16:36:23 <Kermit Alexander II> long-term scheduling was also on the agenda, but I think workflow takes priority
    2015-07-17 16:37:13 <Kermit Alexander II> so essentially, we need to discuss how we decide the specifics (code-wise) of a feature
    2015-07-17 16:37:24 <Kermit Alexander II> stuff like who codes what can be handled on a per-case basis
    2015-07-17 16:38:06 <Kermit Alexander II> but we need to figure out how exactly we're going to specify "okay, this particular feature needs to be coded, here's how the code will look from a birds-eye view"
    2015-07-17 16:38:29 <Gregory Stone> We code it however we can to make it quick and make it clear what it actually does.
    2015-07-17 16:38:59 <Kermit Alexander II> some consistency is necessary, in terms of naming and such
    2015-07-17 16:39:39 <Kermit Alexander II> that's something a coding standard can take care of, though
    2015-07-17 16:39:46 <Gregory Stone> What do you suggest Kermit?
    2015-07-17 16:40:00 <Kermit Alexander II> https://www.drupal.org/coding-standards for instance, drupal's coding standards
    2015-07-17 16:40:41 <Kermit Alexander II> that doc is probably too big to look over now, but you'll see it's pretty specific with how code that goes into drupal has to be written
    2015-07-17 16:40:46 <Kermit Alexander II> not designed, just written
    2015-07-17 16:41:10 <Kermit Alexander II> like, a space between all binary operators, or when to include a new line, etc.
    2015-07-17 16:41:38 <Kermit Alexander II> as far as deciding how a feature will get implemented, I suggest test-driven development
    2015-07-17 16:41:47 <Kermit Alexander II> or just TDD, for short
    2015-07-17 16:42:26 <Kermit Alexander II> TDD essentially involves writing a test, code that uses the code that's yet to be written, and then implementing the code that makes the test pass
    2015-07-17 16:42:34 <arandom stormtrooper> so we cant say for sure until we start to code?
    2015-07-17 16:42:52 <Kermit Alexander II> at the nitty-gritty lowest levels - the internals - no
    2015-07-17 16:43:13 <Kermit Alexander II> but at the level of where other code's going to be using the code that hasn't been written yet, yes, that is something we need to know for sure
    2015-07-17 16:43:41 <Kermit Alexander II> the other nice aspect of TDD is that, assuming you write all your code that way, you get a library of tests built up
    2015-07-17 16:44:02 <Kermit Alexander II> and if all the tests run, your code is (theoretically) bug-free
    2015-07-17 16:44:38 <Kermit Alexander II> the tests also function as documentation - if you want to see how you're supposed to use a certain function, look up the tests that go along with it
    2015-07-17 16:45:48 <arandom stormtrooper> ok this is a bit complex should we talk more Tuesday?
    2015-07-17 16:46:05 <Kermit Alexander II> this is probably something we'll have to talk about in person, yeah
    2015-07-17 16:46:35 <Kermit Alexander II> unless we have some kind of online whiteboard I'm guessing most design decisions are going to have to take place in person
    2015-07-17 16:46:50 <Kermit Alexander II> too hard to explain designs with just text
    2015-07-17 16:47:01 <Kermit Alexander II> so we can save that for tuesday
    2015-07-17 16:47:16 <arandom stormtrooper> greg still with us?
    2015-07-17 16:47:39 <Kermit Alexander II> long-term scheduling is the other thing left on today's agenda
    2015-07-17 16:48:29 <Gregory Stone> I'm here, I've gotta go though, see you guys.
    2015-07-17 16:48:35 <Kermit Alexander II> alright, later
    2015-07-17 16:48:50 <arandom stormtrooper> bye
    2015-07-17 16:49:03 <arandom stormtrooper> and then there where 2
    2015-07-17 16:49:06 <Kermit Alexander II> going to throw up a wiki page where we can stick mechanics ideas
    2015-07-17 16:49:55 <Kermit Alexander II> let's see, what else can we discuss
    2015-07-17 16:50:19 <arandom stormtrooper> nothing major with only the2 of us
    2015-07-17 16:50:39 <Kermit Alexander II> draft an agenda for tuesday?
    2015-07-17 16:51:09 <Gregory Stone> Go for it guys, wiki page sounds good. I'm out
    2015-07-17 16:51:20 <Kermit Alexander II> yeah, I'll send out a link on the google groups
    2015-07-17 16:51:57 <arandom stormtrooper> so the first thing for Tuesday is workload
    2015-07-17 16:52:20 <Kermit Alexander II> workflow needs to get discussed
    2015-07-17 16:52:49 <Kermit Alexander II> what else, what else
    2015-07-17 16:53:03 <arandom stormtrooper> setting at some point
    2015-07-17 16:53:10 <Kermit Alexander II> mechanics still need to get fleshed out and agreed on
    2015-07-17 16:53:18 <arandom stormtrooper> maybe add a small brainstorm bit
    2015-07-17 16:53:53 <Kermit Alexander II> at this point I'm primarily concerned with getting the game's mechanics set in stone, then we can build stuff around that
    2015-07-17 16:54:17 <arandom stormtrooper> alright
    2015-07-17 16:54:35 <arandom stormtrooper> what do you think of a food system?
    2015-07-17 16:54:55 <Kermit Alexander II> https://github.com/DangerOnTheRanger/Project-Panzee/wiki/Mechanics-ideas
    2015-07-17 16:55:13 <Kermit Alexander II> put it up there, then we can talk about everything up on that page tuesday
    2015-07-17 16:55:18 <Kermit Alexander II> be sure to flesh it out a bit
    2015-07-17 16:56:10 <arandom stormtrooper> well should we rap this up?
    2015-07-17 16:56:11 <Kermit Alexander II> so brainstorming, workflow, what else
    2015-07-17 16:56:41 <arandom stormtrooper> hopefuly we have ben to talk to
    2015-07-17 16:56:48 <Kermit Alexander II> if we can't think of anything else, then I'm fine with discussing setting
    2015-07-17 16:58:03 <arandom stormtrooper> I dout we will get that far
    2015-07-17 16:58:03 <Kermit Alexander II> well, I can't think of anything else
    2015-07-17 16:58:31 <arandom stormtrooper> ok well see you Tuesday 
    2015-07-17 16:58:34 <Kermit Alexander II> brainstorming and workflow it is, then
    2015-07-17 16:58:44 <Kermit Alexander II> alright, later
