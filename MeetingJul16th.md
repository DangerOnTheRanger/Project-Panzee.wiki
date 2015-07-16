# Overview

* Decided to pursue a turn-based strategy game
* The game's toolchain will be built upon Python 2.7, cocos2d, waf, and PyInstaller, plus potentially Tiled

# Agenda for next meeting

* Brainstorm game mechanics/features
* Decide on a workflow - how features will be detailed, and who codes what
* Long-term scheduling
* Licensing

# Archive
    
    2015-07-16 13:27:50 <arandom stormtrooper> we about ready? \
	2015-07-16 13:28:07 <Kermit Alexander II> in a minute, yep
	2015-07-16 13:28:29 <Gregory Stone> Yea
	2015-07-16 13:29:09 <Kermit Alexander II> 3 out of 4, now just waiting for Grady
	2015-07-16 13:30:16 <Major Chaos_> Hi
	2015-07-16 13:30:41 <Kermit Alexander II> alrighty then, everybody's together, so I think we can get this show on the road
	2015-07-16 13:31:38 <Kermit Alexander II> so first things first I guess - everyone remember the agenda from tuesday?
	2015-07-16 13:31:49 <Major Chaos_> I
	2015-07-16 13:31:59 <arandom stormtrooper> mostly
	2015-07-16 13:32:10 <Kermit Alexander II> sec, I'll stick it up on pastebin
	2015-07-16 13:33:42 <Kermit Alexander II> http://pastebin.com/ezn5zkmK
	2015-07-16 13:34:16 <arandom stormtrooper> ok so idea comes first
	2015-07-16 13:34:16 <Gregory Stone> Alright, looks good.
	2015-07-16 13:34:30 <Gregory Stone> We have it narrowed down to:
	2015-07-16 13:34:44 <Gregory Stone> Roguelike
	2015-07-16 13:34:58 <Gregory Stone> Turn Based Strategy
	2015-07-16 13:35:09 <Gregory Stone> and turned based MOBA thingy
	2015-07-16 13:35:15 <Kermit Alexander II> right
	2015-07-16 13:35:58 <Kermit Alexander II> on a side note, this conversation is going up on github at some point, and I'm not entirely sure whether github allows you to make wiki pages or whatever private
	2015-07-16 13:36:09 <Kermit Alexander II> though I can remove stuff from the log
	2015-07-16 13:36:20 <Kermit Alexander II> before posting it, that is
	2015-07-16 13:36:30 <Kermit Alexander II> just a quick reminder, that's all
	2015-07-16 13:37:46 <arandom stormtrooper> so should we start to narrow down the options now?
	2015-07-16 13:38:26 <Kermit Alexander II> right
	2015-07-16 13:39:22 <Gregory Stone> I almost feel like maybe we should present more precise ideas, regardless of which of these sorta genres they borrow from before we cross any of these off.
	2015-07-16 13:39:59 <arandom stormtrooper> I have been thinking and a rouge like game that has action/turn based mechanics like the original xcom if you have seen it  
	2015-07-16 13:40:48 <Kermit Alexander II> greg makes a fair point, though on the other hand I'm not sure how prepared any of us were to present any sort of solid idea
	2015-07-16 13:41:31 <Gregory Stone> No but I think we at least need some osrt of gameplay mechanics worked out for something before we decide to do it.
	2015-07-16 13:42:45 <Major Chaos_> That would help narrow it down.
	2015-07-16 13:43:06 <arandom stormtrooper> I was thinking for my idea each entity would have action points that could be used for movement and attacks
	2015-07-16 13:44:02 <Kermit Alexander II> how would you make it different?
	2015-07-16 13:44:11 <Gregory Stone> ^
	2015-07-16 13:44:23 <arandom stormtrooper> what do you mean
	2015-07-16 13:44:27 <Kermit Alexander II> action points are a pretty commonplace mechanic in turn-based strategy games
	2015-07-16 13:44:49 <Kermit Alexander II> so if we're going to implement something along those lines, I'd like for us to mix it up a little
	2015-07-16 13:45:21 <arandom stormtrooper> maybe each turn action points are slightly random? 
	2015-07-16 13:46:17 <Gregory Stone> An idea I had was that we could give people the ability to gain extra action points, but it would benefit the opponent slightly, like giving the opponent more a more points to upgrade units the more extra action points you take.
	2015-07-16 13:46:55 <Major Chaos_> What about the units?
	2015-07-16 13:46:56 <arandom stormtrooper> or your guy get tired and you have less next turn
	2015-07-16 13:47:28 <Major Chaos_> Does a player control 1 unit or more?
	2015-07-16 13:47:35 <Kermit Alexander II> maybe redistributing AP to different characters would be nice, though I think that's already been done
	2015-07-16 13:47:42 <Gregory Stone> We don't know yet.
	2015-07-16 13:48:43 <Gregory Stone> Maybe units could spend HP to take more actions/more costly actions?
	2015-07-16 13:49:01 <Kermit Alexander II> cast from hit points, eh
	2015-07-16 13:49:17 <arandom stormtrooper> or if you go over  you AP foes do more damage
	2015-07-16 13:50:18 <Gregory Stone> Was that an interesting thought "eh" or a dismissal "eh"?
	2015-07-16 13:50:26 <Kermit Alexander II> hah
	2015-07-16 13:50:33 <Kermit Alexander II> more of the former
	2015-07-16 13:50:45 <Major Chaos_> The more AP you use the more likely the chance the unit will suffer above average damage and can't doge, tired units.
	2015-07-16 13:50:58 <Kermit Alexander II> generally speaking I think it's interesting to have health as an offensive resource like that
	2015-07-16 13:51:51 <arandom stormtrooper> we could have magic that you had to sacrifice health to use
	2015-07-16 13:51:57 <Gregory Stone> Yeah me too I've always liked mechanics similar to that. The ability to flip a usually defensive unit into a glass cannon sounds super cool.
	2015-07-16 13:52:22 <Major Chaos_> Blood magic?
	2015-07-16 13:53:25 <arandom stormtrooper> maybe
	2015-07-16 13:54:58 <Gregory Stone> Some units could get more AP allowing them to be more effective generally, but then others with more HP could really explode once or twice a game.
	2015-07-16 13:55:03 <Kermit Alexander II> before I forget, I pastebin'd the rough requirements we had for our game regardless of what genre we picked http://pastebin.com/etTpsKnV
	2015-07-16 13:55:31 <Kermit Alexander II> though I imagine they could change, they're not set in stone at all
	2015-07-16 13:55:58 <arandom stormtrooper> we for got to add randomly generated  
	2015-07-16 13:56:08 <Major Chaos_> Before we start mixing stats, we should define them.
	2015-07-16 13:56:47 <Gregory Stone> Another mechanic a was thinking about for a turn based strat was that you would have around 10 units, and at the beginning of a match you would "draft" from a bunch of units.
	2015-07-16 13:58:14 <arandom stormtrooper> maybe with the asymmetric aspect the "bad guy" drafts units while the "heroes" just have themselves 
	2015-07-16 13:58:38 <Gregory Stone> Drafting is only fresh if you draft against the other players though.
	2015-07-16 13:59:46 <Kermit Alexander II> while I think talking about mechanics has some merit, it's kind of hard to debate them without knowing the sort of game they'll be implemented in, in my opinion
	2015-07-16 14:00:50 <Kermit Alexander II> at this point I think we either need to bite the bullet and pick a genre, or start presenting fully-fledged game ideas
	2015-07-16 14:01:19 <Kermit Alexander II> otherwise I think we run the risk of spinning our wheels, trying to discuss mechanics without having a frame of reference
	2015-07-16 14:01:33 <Major Chaos_> ^
	2015-07-16 14:02:08 <arandom stormtrooper> Lets each try to make an idea real quick and we can decide among them
	2015-07-16 14:02:36 <Major Chaos_> what kind of an idea?
	2015-07-16 14:02:49 <arandom stormtrooper> a game idea
	2015-07-16 14:02:58 <Gregory Stone> Fully Fledged Game Idea: Each player drafts 10-12 units from a list, the duk it out, with the units have a set number of action points each turn with different stuff they can spend them on. And the ability to sacrifice HP for more AP.
	2015-07-16 14:04:13 <Kermit Alexander II> so that would be a turn-based strategy game, right?
	2015-07-16 14:04:20 <Gregory Stone> Yeah
	2015-07-16 14:05:40 <arandom stormtrooper> 2-3 Players control 1 hero unit each in a randomly genned dungeon and try to reach a goal another player drafts less powerful units and trys to stop them all units have some form of AP
	2015-07-16 14:06:46 <Gregory Stone> What is the point in drafting if only 1 player does it? There is no competition between picks so you should just pick the same team of the best units.
	2015-07-16 14:07:16 <Major Chaos_> Let's not start with full fledged game ideas, because we haven't Ever made a game before, and we don't know how it'll pan out, and it restricts us to those lines only.
	2015-07-16 14:07:32 <Kermit Alexander II> hey, I have  ;)
	2015-07-16 14:08:03 <Gregory Stone> It doesn't have to restrict us at all, it is fully open to be changed whenever. It only gives us some direction right now.
	2015-07-16 14:08:20 <Kermit Alexander II> we won't know how it'll pan out to completion, that's going to be the case regardless of experience
	2015-07-16 14:08:36 <Kermit Alexander II> that's just a risk you have to take when doing something remotely original, for better or for worse
	2015-07-16 14:08:41 <Major Chaos_> while this is true, your still setting the scope
	2015-07-16 14:10:06 <Gregory Stone> I would rather have us pick a loose game idea than a genre with no bases to why we should pick one genre over the other besides personally preference.
	2015-07-16 14:10:42 <Gregory Stone> While I love roguelikes and thus would probably not like to see it go I can't think of any mechanics to make a roguelike fresh.
	2015-07-16 14:11:02 <Major Chaos_> ^
	2015-07-16 14:12:28 <Kermit Alexander II> good point, I was having trouble thinking up different stuff for roguelikes myself
	2015-07-16 14:12:54 <Major Chaos_> If we pick a genre it narrows the scope quite a bit. 
	2015-07-16 14:14:02 <arandom stormtrooper> alright so rouge is out tbs is look most likely at the moment
	2015-07-16 14:14:07 <Gregory Stone> That's what I'm saying, picking a genre seriously narrows the scope and limits creative juices and we would base that choice on basically nothing.
	2015-07-16 14:14:30 <Kermit Alexander II> it does look like TBS is what everyone's ideas are leaning towards at the moment
	2015-07-16 14:15:59 <Kermit Alexander II> in any case, if you guys think it'd be better to settle on a specific idea, I'm all for that, but we need to come up with (and agree upon) enough ideas to at least constitute a reasonable portion of a game
	2015-07-16 14:16:23 <Kermit Alexander II> everyone seems to like cast-from-hit-points (me included), though it's a small part of the big picture
	2015-07-16 14:17:08 <Major Chaos_> Maby we should get some metrics
	 
	2015-07-16 14:18:13 <Kermit Alexander II> metrics?
	2015-07-16 14:18:56 <Major Chaos_> surveys on what games people like.
	2015-07-16 14:19:50 <Kermit Alexander II> at this point I'm afraid of stepping outside the boundary we set up from tuesday
	2015-07-16 14:20:14 <Kermit Alexander II> going back to square one would be, well, going back to square one
	2015-07-16 14:20:14 <Major Chaos_> (I'm taking metrics from "Extra Credits" where it means surveys)
	2015-07-16 14:20:25 <Major Chaos_> true
	2015-07-16 14:20:50 <arandom stormtrooper> I think we need to focus on the plan we set out 
	2015-07-16 14:22:47 <arandom stormtrooper> we seem to be getting of track
	2015-07-16 14:23:10 <Kermit Alexander II> somewhat, yes
	2015-07-16 14:23:55 <Kermit Alexander II> TBS seems to be what everyone's leaning towards, no?
	2015-07-16 14:23:58 <Gregory Stone> All in favor of TBS?
	2015-07-16 14:24:19 <Kermit Alexander II> can't recall anyone putting out any ideas that didn't have to do with TBS
	2015-07-16 14:24:25 <Major Chaos_> what is tbs
	2015-07-16 14:24:32 <Kermit Alexander II> turn-based strategy
	2015-07-16 14:24:45 <Major Chaos_> right
	2015-07-16 14:25:06 <Kermit Alexander II> if we define our genre, then we can look at similar games, read up on them, etc.
	2015-07-16 14:25:13 <arandom stormtrooper> so do we want our game to be some what like super chess?
	2015-07-16 14:25:38 <Kermit Alexander II> that's something I think we can save for friday
	2015-07-16 14:25:46 <Gregory Stone> ^
	2015-07-16 14:25:52 <Kermit Alexander II> we originally planned to just pick our base genre
	2015-07-16 14:26:01 <Major Chaos_> But a genre is limiting.
	2015-07-16 14:26:11 <Gregory Stone> So I think we have decided on TBS. Now we need to decide on tech.
	2015-07-16 14:26:25 <Kermit Alexander II> there's a heck of a lot of room for creativity in a single genre
	2015-07-16 14:26:42 <Gregory Stone> ^
	2015-07-16 14:26:51 <Gregory Stone> Especially TBS
	2015-07-16 14:26:58 <Major Chaos_> most of that space has already been thought of.
	2015-07-16 14:27:07 <arandom stormtrooper> we forgot to name the project 
	2015-07-16 14:27:14 <Kermit Alexander II> going off TBS, you've got stuff like fire emblem on one hand, and the hybrid turn-based/real-time approach of valkyria chronicles, to use two examples
	2015-07-16 14:27:25 <Kermit Alexander II> (go buy valkyria chronicles, guys_
	2015-07-16 14:27:49 <arandom stormtrooper> can we do real time?
	2015-07-16 14:27:57 <Major Chaos_> sure, single player
	2015-07-16 14:28:16 <Kermit Alexander II> real-time multiplayer is not something I'd be keen on tackling
	2015-07-16 14:28:20 <Kermit Alexander II> but we can discuss that friday, I think
	2015-07-16 14:28:35 <Kermit Alexander II> we do need to come up with some kind of codename for the project so I can throw up a github repo
	2015-07-16 14:29:38 <arandom stormtrooper> we could just call it super chess for now
	2015-07-16 14:29:56 <Kermit Alexander II> that's a wee bit too specific for my tastes
	2015-07-16 14:30:31 <Kermit Alexander II> ideally, I think a relatively generic codename would be best, since we have no idea what's going to go into our game at this point
	2015-07-16 14:30:41 <Kermit Alexander II> something monkey-related, perhaps?
	2015-07-16 14:31:42 <arandom stormtrooper> banana board since it will most likely look lick a board game 
	2015-07-16 14:32:57 <arandom stormtrooper> like*
	2015-07-16 14:33:37 <Gregory Stone> SoftwireMunkeeProject
	2015-07-16 14:34:03 <Kermit Alexander II> project panzee, anyone?
	2015-07-16 14:34:16 <arandom stormtrooper> panzee?
	2015-07-16 14:34:25 <Kermit Alexander II> like chimpanzee
	2015-07-16 14:34:42 <arandom stormtrooper> sure why not?
	2015-07-16 14:34:54 <Gregory Stone> Sure it's an idea
	2015-07-16 14:35:04 <Gregory Stone> Sounds good to me
	2015-07-16 14:36:13 <Kermit Alexander II> it's something that'll almost certainly change as soon as we set our game's mechanics and stuff in stone
	2015-07-16 14:36:25 <Kermit Alexander II> so I don't think it's all that big a deal
	2015-07-16 14:36:57 <Major Chaos_> What systems do we want in our game? Mode:(Multiplayer, Singleplayer)  
	Camera:(Thirdperson, Fourthperson, Topdown) World Processing:(Realtime, 
	Turnbased) Level:(Randomly generated, Static) Time era:(Modern, etc) 
	Realistic:(Yes,Sort of, No) Level type:(Ground, Space) Player can 
	control how many units? What are units?
	2015-07-16 14:37:02 <Kermit Alexander II> if there aren't any objections to it, then I'll make the github repository near the end of meeting
	2015-07-16 14:37:11 <Kermit Alexander II> let's mull that over friday, I think
	2015-07-16 14:37:22 <Major Chaos_> yep
	2015-07-16 14:37:25 <Kermit Alexander II> we still have to discuss tech and recruiting
	2015-07-16 14:37:59 <Kermit Alexander II> if we have time after that, sure though
	2015-07-16 14:38:26 <arandom stormtrooper> any one made contacted with ben yet?
	2015-07-16 14:38:39 <Gregory Stone> We should use either Python or C++ personally I would prefer Python since I already know some Python but I think C++ is a good Idea.
	2015-07-16 14:38:49 <Kermit Alexander II> got him on steam, next time I see him online I'll see if I can get a hold of him
	2015-07-16 14:38:50 <Major Chaos_> C++
	2015-07-16 14:39:08 <Gregory Stone> Also I think we should recruit Alex, he's smart.
	2015-07-16 14:39:53 <Kermit Alexander II> forgot to contact him, if I can get a hold of him before friday's meeting I'll do my best to get him in here
	2015-07-16 14:40:14 <Kermit Alexander II> though we had tech first on the agenda, so let's focus on that
	2015-07-16 14:40:27 <Kermit Alexander II> though thanks, I had totally forgot to contact him, heh
	2015-07-16 14:40:46 <Gregory Stone> If Grady wants to do C++ that sounds good to me
	2015-07-16 14:41:10 <Major Chaos_> pointers are awsome
	2015-07-16 14:41:32 <arandom stormtrooper> never tried C++ but I doubt you guy will let me do this in labview
	2015-07-16 14:41:46 <Kermit Alexander II> pretty safe assumption, yes
	2015-07-16 14:41:59 <Gregory Stone> If you mention Labview someone might hurt you.
	2015-07-16 14:42:04 <Kermit Alexander II> most likely me
	2015-07-16 14:42:26 <Major Chaos_> this is hilarious. 
	2015-07-16 14:42:56 <Kermit Alexander II> far as C++ goes, I think the biggest obstacle (sheer monstrosity and scope of the language itself notwithstanding) is that the whole compiling process becomes a pain when you throw game mechanics into the mix
	2015-07-16 14:43:16 <Major Chaos_> ?
	2015-07-16 14:43:17 <arandom stormtrooper> I was going to say you guys cant hurt me thru the computer then I remembered who we are
	2015-07-16 14:43:40 <Major Chaos_> well just make your computer detonate.
	2015-07-16 14:43:48 <arandom stormtrooper> so if not c++ then what?
	2015-07-16 14:44:07 <Kermit Alexander II> if you take a look at any major C++ or otherwise statically-typed game engine out there (unreal, unity, source, cryengine, yadda yadda), there's always a scripting language to go along with it, to implement game logic
	2015-07-16 14:44:32 <Kermit Alexander II> if you guys want to learn potentially two programming languages and how to design at the same time, that's totally fine by me  ;)
	2015-07-16 14:44:43 <Gregory Stone> So we should just do python and C++?
	2015-07-16 14:44:54 <Major Chaos_> I've done game mechanics in C++ it's not That hard
	2015-07-16 14:45:31 <Kermit Alexander II> trust me, as someone who's done C++ gamedev and seen other people do it, coding the mechanics into a statically-type language is typically not something you wanna do
	2015-07-16 14:46:19 <arandom stormtrooper> on the notes we said C++ and lua should we try that?
	2015-07-16 14:46:50 <Kermit Alexander II> again, most major game engines have a scripting language with them for good reason
	2015-07-16 14:47:06 <Kermit Alexander II> C++ and lua would be fine, but that's two programming languages
	2015-07-16 14:47:27 <Major Chaos_> This will give us extra flexibility.
	2015-07-16 14:48:13 <Major Chaos_> and speed
	2015-07-16 14:48:16 <Kermit Alexander II> the main reason I'd say to use C++ over python would be speed, and I don't really see us having any CPU-bound tasks except maaaaybe procedural map generation or AI, if we end up doing those things
	2015-07-16 14:48:36 <Kermit Alexander II> my personal suggestion would be to code stuff in python, then use C++ for the bottlenecks
	2015-07-16 14:48:52 <arandom stormtrooper> alright lets do that
	2015-07-16 14:48:58 <Kermit Alexander II> that way we get simple, readable code and speed where we need it
	2015-07-16 14:49:12 <Major Chaos_> they did that in sims
	2015-07-16 14:49:23 <Kermit Alexander II> eve online as well
	2015-07-16 14:49:44 <Kermit Alexander II> it's not something I just came up with, heh
	2015-07-16 14:50:03 <arandom stormtrooper> so are we in agree ment?
	2015-07-16 14:50:17 <Gregory Stone> Yeah sounds good to me.
	2015-07-16 14:50:37 <Major Chaos_> ok
	2015-07-16 14:50:43 <Major Chaos_> I'm in
	2015-07-16 14:51:00 <arandom stormtrooper> thats all of us 
	2015-07-16 14:51:17 <arandom stormtrooper> now to step 4
	2015-07-16 14:51:21 <Kermit Alexander II> far as other tech goes, I think cocos2d should be our main development platform
	2015-07-16 14:51:34 <Major Chaos_> cocos2d?
	2015-07-16 14:51:44 <Kermit Alexander II> http://python.cocos2d.org/
	2015-07-16 14:52:10 <Kermit Alexander II> high-level enough that we don't have to write much boilerplate while still largely leaving us to our own devices
	2015-07-16 14:52:18 <Major Chaos_> interesting
	2015-07-16 14:52:37 <Major Chaos_> is it mutiplatform?
	2015-07-16 14:52:52 <Kermit Alexander II> all 3 major desktop OSes (win/linux/osx), yeah
	2015-07-16 14:53:01 <Major Chaos_> ok
	2015-07-16 14:53:32 <Kermit Alexander II> also it has out-of-the-box support for tiled
	2015-07-16 14:54:09 <Kermit Alexander II> which is probably as good as it gets with regards to open-source map editors - http://www.mapeditor.org/
	2015-07-16 14:54:30 <Kermit Alexander II> I know we already talked about procedural generation a lot, but this leaves another option available to us
	2015-07-16 14:54:56 <arandom stormtrooper> it would be cool if we had both
	2015-07-16 14:55:05 <Kermit Alexander II> we could do that, yeah
	2015-07-16 14:55:19 <Major Chaos_> how are we going to get that into our game?'
	2015-07-16 14:55:29 <Kermit Alexander II> cocos2d can read the maps tiled makes
	2015-07-16 14:55:44 <Major Chaos_> from files
	2015-07-16 14:55:45 <Gregory Stone> That's brilliant
	2015-07-16 14:56:16 <Major Chaos_> or do we have to read the file then give it to cocos2d? 
	2015-07-16 14:56:17 <arandom stormtrooper> if our maps looked that nice I would be happy 
	2015-07-16 14:56:39 <Kermit Alexander II> we just say "hey, here it is on disc" and cocos does the rest
	2015-07-16 14:56:48 <Major Chaos_> ok
	2015-07-16 14:56:59 <Kermit Alexander II> though obviously we have to actually implement the underlying object, like collision and AI and stuff like that
	2015-07-16 14:57:11 <Kermit Alexander II> but tiled will handle the layout/placement for us
	2015-07-16 14:57:29 <Major Chaos_> ok
	2015-07-16 14:57:41 <Major Chaos_> what about units?
	2015-07-16 14:57:50 <Kermit Alexander II> how nice the maps look totally depend on how good the onboard artist is (if we have one), though the sky's the limit with tiled for the most part
	2015-07-16 14:57:54 <Kermit Alexander II> what about them?
	2015-07-16 14:58:19 <Major Chaos_> how does cocos2d move, rotate, and animate them?
	2015-07-16 14:58:21 <Kermit Alexander II> we can place those with tiled too, if that's what you meant
	2015-07-16 14:58:23 <Kermit Alexander II> oh
	2015-07-16 14:58:45 <Kermit Alexander II> it gives you a sprite class, it's up to you how to move it and stuff from there
	2015-07-16 14:58:56 <Major Chaos_> ok
	2015-07-16 14:59:46 <Kermit Alexander II> other than cocos and potentially tiled, I only forsee us possibly needing libraries for networking and for a HUD/GUI
	2015-07-16 15:00:00 <arandom stormtrooper> 30 min left  till soft stop
	2015-07-16 15:00:17 <Kermit Alexander II> yep, though we did decide on most of the important stuff already
	2015-07-16 15:00:46 <Kermit Alexander II> far as the other libraries go, that'll be something that's researched over the course of today and tomorrow, I suppose
	2015-07-16 15:01:08 <Kermit Alexander II> since I don't think any of us know enough about the options to make a comment at this point
	2015-07-16 15:02:10 <Kermit Alexander II> far as communication goes, how is everyone liking hangouts
	2015-07-16 15:02:36 <arandom stormtrooper> not bad
	2015-07-16 15:02:42 <Major Chaos_> good
	2015-07-16 15:02:48 <Kermit Alexander II> was thinking about using google groups for non-realtime stuff
	2015-07-16 15:02:57 <Kermit Alexander II> plus github, obviously
	2015-07-16 15:03:07 <Gregory Stone> Hangouts is fine, I think we should shoot for video in the future, as It would really speed stuff up and in the future let us work and talk at the same time.
	2015-07-16 15:03:26 <Kermit Alexander II> github will handle source code hosting/website hosting/issue tracking for us, so that's no biggie
	2015-07-16 15:03:45 <Kermit Alexander II> considered video, though it's a lot harder to archive video conversations
	2015-07-16 15:04:10 <Gregory Stone> That is true
	2015-07-16 15:04:26 <arandom stormtrooper> we should only use video for small thing like a snag someone needs help with
	2015-07-16 15:04:47 <Major Chaos_> if it requires a video
	2015-07-16 15:05:11 <Kermit Alexander II> though video is definitely faster, yeah
	2015-07-16 15:06:12 <Major Chaos_> for the archive anyways
	2015-07-16 15:06:51 <arandom stormtrooper> so we ready to move to the next step?
	2015-07-16 15:07:01 <Major Chaos_> I
	2015-07-16 15:07:05 <Kermit Alexander II> oh, real quick before we finish on tech
	2015-07-16 15:07:18 <Kermit Alexander II> for our build system I recommend going with waf
	2015-07-16 15:07:45 <Kermit Alexander II> manually zipping our game up for distribution is pretty much out of the question, so we need some sort of build system
	2015-07-16 15:07:56 <arandom stormtrooper> alright
	2015-07-16 15:08:31 <Kermit Alexander II> if we end up going the Python/C++ hybrid route, having a build system to automatically compile the C++ code for us will be indispensable 
	2015-07-16 15:08:55 <arandom stormtrooper> all in favor? 
	2015-07-16 15:09:07 <Gregory Stone> I
	2015-07-16 15:09:09 <Kermit Alexander II> there's other options (scons, cmake, jam, bam, etc.) but waf uses python to describe what needs to get built and how
	2015-07-16 15:09:19 <arandom stormtrooper> I
	2015-07-16 15:09:26 <Major Chaos_> I
	2015-07-16 15:09:39 <arandom stormtrooper> motion passed
	2015-07-16 15:09:50 <Kermit Alexander II> https://waf.io/ just for posterity's sake
	2015-07-16 15:10:21 <Kermit Alexander II> if we ever want to actually distribute our game to non-technical people, packing the whole thing up into a binary will be necessary as well
	2015-07-16 15:10:38 <Kermit Alexander II> for that I recommend pyinstaller https://github.com/pyinstaller/pyinstaller/wiki
	2015-07-16 15:10:51 <Kermit Alexander II> takes python code and wraps it up into a nice executable
	2015-07-16 15:11:00 <arandom stormtrooper> so we done with tech?
	2015-07-16 15:11:03 <Kermit Alexander II> so you don't have to have python installed separately on the machine you run it on
	2015-07-16 15:11:22 <Kermit Alexander II> yeah, I'd say so
	2015-07-16 15:11:40 <Kermit Alexander II> only other topic I can recall is recruiting
	2015-07-16 15:11:45 <Gregory Stone> We gonna talk about our Agendas for Tomorrow now?
	2015-07-16 15:12:04 <Kermit Alexander II> we can, though if you guys want to discuss recruiting in greater detail I'm cool with that as well
	2015-07-16 15:12:34 <arandom stormtrooper> lets just say if you see Ben get him for Friday 
	2015-07-16 15:12:51 <Gregory Stone> And get Alex for Friday
	2015-07-16 15:12:55 <Kermit Alexander II> yeah, I'll do my best to grab a hold of him and Alex
	2015-07-16 15:13:20 <Kermit Alexander II> do you guys want to open up contribution to people outside the team at all?
	2015-07-16 15:13:28 <Kermit Alexander II> think we may have briefly discussed that tuesday
	2015-07-16 15:13:45 <arandom stormtrooper> lets pin that till then
	2015-07-16 15:13:54 <Gregory Stone> I'm okay with it, as long as we are still learning and doing stuff.
	2015-07-16 15:14:34 <Kermit Alexander II> if this becomes a non-trivial game I can guarantee there will be people sending in code enhancements
	2015-07-16 15:14:45 <Kermit Alexander II> so it's something to think about, at the very least
	2015-07-16 15:14:48 <Major Chaos_> What are the restrictions for recruiting?  
	2015-07-16 15:15:03 <Kermit Alexander II> that's what I was asking - should there be any
	2015-07-16 15:16:16 <Major Chaos_> maby, depends on who, how, terms
	2015-07-16 15:16:23 <Kermit Alexander II> though I think we can cross that bridge when we get to it
	2015-07-16 15:16:48 <Kermit Alexander II> we got a bit of time left before the soft stop point, so I think we should start talking about tomorrow's agenda
	2015-07-16 15:16:59 <arandom stormtrooper> so all in favor of moving to agenda?
	2015-07-16 15:17:03 <Major Chaos_> another thing, will are code be opensource?
	2015-07-16 15:17:21 <Kermit Alexander II> yeah, it will - I'd have to pay for a private repo on github otherwise
	2015-07-16 15:17:31 <Kermit Alexander II> we can talk licensing tomorrow, or today if time permits, I guess
	2015-07-16 15:17:41 <Major Chaos_> ok
	2015-07-16 15:17:48 <Gregory Stone> Let's move on to the agenda.
	2015-07-16 15:18:06 <Kermit Alexander II> mechanics/features brainstorming is something I think we should do tomorrow
	2015-07-16 15:18:25 <Kermit Alexander II> that might carry over into tuesday's meeting
	2015-07-16 15:18:35 <arandom stormtrooper> Lets bring that list you made a well 
	2015-07-16 15:18:45 <Kermit Alexander II> list?
	2015-07-16 15:19:23 <arandom stormtrooper> What systems do we want in our game? Mode:(Multiplayer, Singleplayer)  Camera:(Thirdperson, Fourthperson, Topdown) World Processing:(Realtime, Turnbased) Level:(Randomly generated, Static) Time era:(Modern, etc) Realistic:(Yes,Sort of, No) Level type:(Ground, Space) Player can control how many units? What are units?
	2015-07-16 15:19:58 <Kermit Alexander II> also tomorrow I think we should start thinking about a workflow
	2015-07-16 15:20:36 <Kermit Alexander II> how do we decide upon a design (technical, not mechanic) for certain parts of the code, how do we record what the design needs to accomplish, etc.
	2015-07-16 15:21:02 <arandom stormtrooper> so 
	2015-07-16 15:21:22 <arandom stormtrooper> 1 brainstorm 2 work flow
	2015-07-16 15:22:09 <Kermit Alexander II> long-term schedule is something we might want to consider
	2015-07-16 15:22:20 <Kermit Alexander II> long-term being 4-6 months-ish
	2015-07-16 15:23:19 <arandom stormtrooper> 3 long term
	2015-07-16 15:23:34 <arandom stormtrooper> should that be it?
	2015-07-16 15:23:58 <Kermit Alexander II> feel free to weigh in guys, I'm just putting out suggestions
	2015-07-16 15:23:59 <Gregory Stone> Yeah we are going to want to give most of our time to brainstorming.
	2015-07-16 15:24:06 <arandom stormtrooper> also new guy need to be briefed if we get them
	2015-07-16 15:24:56 <Kermit Alexander II> licensing is also something I'd like to discuss tomorrow
	2015-07-16 15:25:05 <Kermit Alexander II> though I don't see that taking much time
	2015-07-16 15:25:18 <Major Chaos_> Is there going to be a stop\produce date?
	2015-07-16 15:25:36 <Kermit Alexander II> a soft date to work towards maybe, but no hard date
	2015-07-16 15:25:43 <arandom stormtrooper> alright so I think that a full agenda  
	2015-07-16 15:26:10 <Kermit Alexander II> anyone else have anything they'd like to add/change?
	2015-07-16 15:26:37 <Kermit Alexander II> brainstorming is probably going to take up the lion's share of time come friday
	2015-07-16 15:26:48 <arandom stormtrooper> 1. brainstorm 2. workflow 3. long term 4. legal jargon 
	2015-07-16 15:26:54 <arandom stormtrooper> that seem good?
	2015-07-16 15:27:11 <Major Chaos_> looks good
	2015-07-16 15:27:46 <Kermit Alexander II> couple things I'd like to go over before/if we break
	2015-07-16 15:28:02 <Kermit Alexander II> how does making a google group sound for non-realtime communication?
	2015-07-16 15:28:11 <Kermit Alexander II> think I touched on it briefly like an hour ago
	2015-07-16 15:28:23 <arandom stormtrooper> We could do that
	2015-07-16 15:29:32 <arandom stormtrooper> send me a notice if it gets set up
	2015-07-16 15:29:38 <Kermit Alexander II> flat email works, but I think it'd be easier to keep track of if  we had a group
	2015-07-16 15:30:23 <Gregory Stone> Yeah sounds good
	2015-07-16 15:30:51 <Kermit Alexander II> okay, I'll make one then
	2015-07-16 15:30:51 <arandom stormtrooper> and soft break
	2015-07-16 15:31:02 <Kermit Alexander II> should be up within about 15 mins
	2015-07-16 15:31:06 <Kermit Alexander II> also https://github.com/DangerOnTheRanger/Project-Panzee
	2015-07-16 15:31:30 <Kermit Alexander II> once you guys make github accounts I can add you as collaborators, so you can modify the repository and wiki
	2015-07-16 15:31:49 <arandom stormtrooper> ok I'll do that
	2015-07-16 15:32:15 <Kermit Alexander II> so quick list of software to install - git, python (2.7, not 3), and cocos2d
	2015-07-16 15:32:27 <Kermit Alexander II> far as code editing goes anything works
	2015-07-16 15:33:09 <Kermit Alexander II> personally I'm going to be using github's atom editor since that's what I'm comfortable with + it was meant to work with github, but if you have eclipse/netbeans/etc. installed that works too
	2015-07-16 15:33:53 <Kermit Alexander II> quick reminder that there are multiple versions of cocos2d out there meant for different languages, the one we'll be using is http://python.cocos2d.org/
	2015-07-16 15:34:15 <Kermit Alexander II> this whole conversation should be up on the project wiki inside like 15 mins
	2015-07-16 15:34:36 <Kermit Alexander II> and I'll probably be hanging out here till like 5-ish myself
	2015-07-16 15:34:58 <Major Chaos_> grop
	2015-07-16 15:34:59 <Major Chaos_> group*
	2015-07-16 15:35:10 <Kermit Alexander II> yeah, I'm making that now
	2015-07-16 15:36:28 <arandom stormtrooper> I set up a github
	2015-07-16 15:36:40 <Kermit Alexander II> what's your username there?
	2015-07-16 15:37:05 <arandom stormtrooper> Munkee-Ninja
	2015-07-16 15:37:32 <Kermit Alexander II> and added
	2015-07-16 15:38:39 <arandom stormtrooper> I did not get a message 
	2015-07-16 15:39:34 <Kermit Alexander II> http://i.imgur.com/viUHbpj.png
	2015-07-16 15:39:44 <Kermit Alexander II> far as I can tell, you're a collaborator now
	2015-07-16 15:41:23 <arandom stormtrooper> maybe I am now 
	2015-07-16 15:41:27 <Kermit Alexander II> google group invite sent
	2015-07-16 15:41:33 <arandom stormtrooper> I will play with it a bit
	2015-07-16 15:41:34 <Kermit Alexander II> oops
	2015-07-16 15:41:37 <Kermit Alexander II> wrong group
	2015-07-16 15:42:10 <Major Chaos_> my GitHub name is MajorChaos
	2015-07-16 15:42:48 <Kermit Alexander II> added
	2015-07-16 15:42:55 <Kermit Alexander II> also proper group invite sent
	2015-07-16 15:43:23 <arandom stormtrooper> I got it
	2015-07-16 15:43:57 <arandom stormtrooper> so we going to break?
	2015-07-16 15:44:04 <Kermit Alexander II> for stuff like resources/tutorials/other stuff we don't all need to be present at the same time for, I foresee us using groups
	2015-07-16 15:44:25 <Kermit Alexander II> personally I'll be online till around 5-ish, BEST is trying to meet today, I think
	2015-07-16 15:45:05 <Kermit Alexander II> so I can't talk past 5
	2015-07-16 15:45:30 <Major Chaos_> I'll be around for a while too
	2015-07-16 15:45:33 <arandom stormtrooper> alright
	2015-07-16 15:45:46 <arandom stormtrooper> well good meeting 
	2015-07-16 15:45:58 <Kermit Alexander II> yeah, I think we got a fair amount accomplished
	2015-07-16 15:46:23 <Kermit Alexander II> everything we set out to do and then some
	2015-07-16 15:46:41 <arandom stormtrooper> and only 15 min over
	2015-07-16 15:46:46 <Kermit Alexander II> heh
	2015-07-16 15:46:53 <Major Chaos_> still good
	2015-07-16 15:47:43 <Kermit Alexander II> not sure what else there is to discuss between now and friday though, at least in here
	2015-07-16 15:47:51 <Kermit Alexander II> possible sources of inspiration for mechanics, maybe?
	2015-07-16 15:47:52 <Kermit Alexander II> dunno
	2015-07-16 15:48:16 <Major Chaos_> And installing software
	2015-07-16 15:48:32 <Kermit Alexander II> yeah, if you guys need help installing stuff I can help out
	2015-07-16 15:48:43 <Kermit Alexander II> git used to be a pain to install on windows, though it's pretty straightforward now
	2015-07-16 15:49:02 <arandom stormtrooper> what time is the next meet?
	2015-07-16 15:49:06 <Kermit Alexander II> python 2.7 + latest cocos2d + git is all I think that's necessary for now
	2015-07-16 15:49:21 <Major Chaos_> how do I get your project on my computer, clone on desktop?
	2015-07-16 15:49:26 <Kermit Alexander II> friday at 3PM is what we agreed upon
	2015-07-16 15:49:38 <Kermit Alexander II> you'll need git installed to clone it, yeah
	2015-07-16 15:49:38 <arandom stormtrooper> alright I will be there
	2015-07-16 15:50:37 <Kermit Alexander II> probably going to throw up a post on google groups with links to tutorials, relevant games, and stuff
	2015-07-16 15:50:48 <Major Chaos_> I'll be there too
	2015-07-16 15:50:54 <Kermit Alexander II> alright, sweet
	2015-07-16 15:51:27 <arandom stormtrooper> anything left before we break?
	2015-07-16 15:51:40 <Kermit Alexander II> nothing I can think of
	2015-07-16 15:51:54 <Kermit Alexander II> if you guys need help installing stuff today or tomorrow, just let me know
	2015-07-16 15:52:01 <arandom stormtrooper> k
	2015-07-16 15:52:07 <Kermit Alexander II> other than that, friday's meeting + google groups should cover everything
	2015-07-16 15:52:59 <Kermit Alexander II> with that I'll throw this conversation up on the project wiki, I think
