# Rethinking Planet Wars

At first I'd like to ponder what role Planet Wars have in Zero-K. You can experience casual, freestyle, clusterfuck battles in custom rooms, fair and competitive environment of 1v1, 2v2, 3v3 battles in matchmaker. If it's point was to be any of those two, it would be redundant.

For me planet wars are MMO campaign and friendly rivalry of factions. As all campaigns and single player it needs to embrace asymmetric design (defender has extra structures etc., ai always has more stuff than you do). In order to complete that design asymmetric tools for attackers should be introduced as well. You should not expect always fair matches, and goal shouldn't always be total victory.

## Synchronous system

Current system is turn based (synchronous) which has its benefits and flaws:

+ ensures that each faction no matter how numerous has equal opportunity to attack and defend
+ makes it easy to predict possible outcomes  (like influence change after battle, number of turns to win while powering artifacts)
- is not very scalable - it worked for 50-ish people, the more the people the higher coordination it requires
- assumes perfect coordination as equal opportunity to attack/defend means also that wasted opportunity (say by miscommunication and getting a newbie on a crucial battle) is frustrating for everyone involved
- because it's turn based and each battle counts (equally) it promotes a lot of elitist behavior where you always want to put your strongest soldiers in all battles
- it creates stalling strategy where you make everyone else wait by issuing battle in last minutes of your time (usually waiting for your strong players to finish battle) - wasting everyone's time
- has lots of inherent delays - waiting for one another to enter battle

## Assumptions I made while making design decisions:
* people want to feel in control - both generals controlling soldiers or soldiers choosing their battles
* everyone wants to feel useful and being able to contribute - reality won't change and high elo player will always be more useful with their ability to win more battles, but there should be ways to contribute for everyone
* people want to see progress they make with effort they put in - that means being able to do something with your planet, empower yourself in planet wars battles with your effort (like upgrading your commander for upcoming battles)


# Asynchronous system for Planet Wars

"Turns" are replaced with micro turns or "time ticks". Time tick is fundamental time interval in which everything is quantized. Let us assume that "time tick" is 5 seconds for now. This value
should be dynamically changing together with total activity function spanning from 2 sec to 8 sec:

[img]https://imgur.com/fa4Xmdx[/img]

Actions should be queued to next time tick, but viewing of certain things can be interpolated to be more fluid (like influence change per time, or metal income)

## Attack and defense under new system

Battles can be done in full parallel. Launching an attack or defense consists of the following phases:
1. Start a squad
2. Invite people to your squad / add people from your faction's "Looking for squad" list
3. Choose attack's target and purpose:
 - target - for attack usual planets or new goals - for defense - incoming attack
 - purpose: one of the four: influence, sabotage, pillage, defense
4. Assign tools and resources for your squad - like dropships or bombers that will accompany the attack - after this step selected resources are reserved - you don't need to confirm use of resources that are assigned to any of the squad members
- customizable by faction leader: certain resources or amounts above X has to be confirmed by at least lieutenant
- certain tools can be assigned to certain missions: dropships help influence attacks (and pillage attacks?), bombers help sabotage attacks, (interceptors? help defense)
- more exotic and rare tools are later to be mentioned
- attacks require FTL commander capsules from each squad member
5. Queue in confirmation phase:
 - after 5 min (60 ticks) - the attack/defense will auto-confirm and launch, it can be sped up by the general confirming your attack.
 - the initiative can be stopped by the general (for strategic reasons: denied access of tools for the mission, or you are needed elsewhere) - then the squad is reverted to step 3 or 4
 - you or any of the squad members can change your mind and cancel it yourself
 6. Finalizing - all reserved resources are used/put on cooldown and battle/attack is registered.

### Attack and defense results and relationship

In case of the attack: after all above steps are passed, an attack is launched. This does not mean immediate start of the battle. In game sense, it means that the commanders are on the planet and are progressing towards goal in real time until interrupted (defense arrives). They do so with following function:

[img]https://imgur.com/yp23zI2[/img]

In lore sense it means that the commanders in the assault are travelling to the planet, establishing base, fighting towards main objective and finalizing, entrenching. That is, if assault is undefended, it will make progress towards its goal (influence, pillage, ) with effectiveness over time equal to the derivative of the above function, as seen on picture below.

[img]https://i.stack.imgur.com/QdlcW.jpg[/img]

The progress is stopped when defenders arrive and process is paused until battle finishes.

Some remarks:
* Attackers at any point can flee the battle, keeping the progress made thus far.
* "Travel time" is grace period - time for defenders to react without penalty. Delaying the reaction will  result in some of the progress being made for free.
* Let's see how proposed changes address mentioned issues.
* You can participate in only one defense/attack at the time, possibly it should be exclusive with matchmaker (but not casual rooms)
* Attack is looking for zero-k battle, defense is immediately starting the battle
* Players participating in the attack are visible to the opponent, but only after travel time has passed

When defense responds, everyone has 1 minute (30 ticks) to confirm participation. Unconfirmed or denied  participation results in player being replaced by ai of strength equal to faction's ai strength in that area (more on that later) - usually that will be in defender's favor.

The battle can result in varying degree of success, depending on survival of command center and result of the battle:
- when battle is lost, but enemy command center is destroyed it results in partial failure (20% effectiveness)
- when battle is won, but your command center is destroyed it results in partial success (80% effectiveness)
- in other cases the result is either total failure (0% effectiveness) or total success (100%)
- sabotage runs result in 100% success if target structure is destroyed no matter the result.
- pillage runs are effective proportionally to the amount of storages destroyed during the battle (more in pillage run mechanics)

After the battle, remaining progress from the start of the battle (the first graph) multiplied by effectiveness gets applied over the game duration (rounded to the whole time ticks number, minimum 180 ticks).

All of the process resembles a bit of a matchmaker:
- assembling party
- looking for opponents (launching assault)
- game found! (defenders arrived)

## Influence, pillage, sabotage differences

### Influence

Influence battle is regular battle as is now:
- during the battle all structures are represented on the battlefield, when destroyed in battle,
they get damaged by up to 30% depending on the mission success
- battle result is influence change on the planet, base attack value is current base attack value
- base attack value is improved by the dropships, 5% per dropship, up to 250% (max 50 dropships)

### Sabotage 

Sabotage is targeted towards single structure:
- during the battle, selected building (possibly buildings complex, like metal extractors, energy structures, shipyard) and defense structures are present.
- all buildings that are not target of sabotage if destroyed during the battle are damaged by 30% (as usual in battles)
- bombers increase destruction potential by 10% each, up to 100% (10 max)
- base sabotage value of an assault is 100% (most buildings with total success can be completely destroyed with 5 bombers and full success, or less success and multiple sabotage runs)
- evacuating the building during sabotage run can prevent victory by destruction of this building, but when the battle is won by agressors, the full damage still is applied to the building.

Sabotage applies its damage for the building according to the usual sigmoidal function, yet if it is defended then the remainder of the damage happens in single tick. All other building damages are applied in point the battle finished to all other
[spoiler]
old idea:
> After battle all results of buildings damage are applied over battle's duration in the remainder of sigmoidal function's fashion (scaled so that at battle start the result is 0 and at the battle end the result is 100% of the damage dealt). // this possibly needs rethinking, maybe fixed linear function for fixed duration for buildings is better because of predictability [or even discrete point in time damage], making sabotage runs an exception).
[/spoiler]

### Pillage

Pillage runs are easy to partially succeed and always results in (varied) amount of success. It's point is to sabotage enemy energy and metal production and steal all metal that you can manage. Even veterans (defenders) vs newbies (agressors) can have trouble achieving full success (preventing any pylon being destroyed).

Mission purpose is raiding tanky pylon-storage hybrids that appear on the map. Depending on the map size 6-12 pylons can appear, each destroyed pylon gives 1/number_of_generated_pylons progress towards pillage effectiveness. Destroying enemy command center gives 20% effectiveness. Mission can achieve maximum of 100% effectiveness. Effectiveness is multiplied by remaining pillage success potential (the sigmoidal function).

In pillage runs only economy buildings and defense structures are present.

Full success results in:
- depleting (disabling) pillaged metal extractor on this planet for:
 max(success * 1440 ticks (2 hours) - mex_plungered_ticks, 0), acquiring 35% of the metal that would be produced in those ticks,
- destroying 20% * success of reclaim field present on the planet, retrieving 35% of metal destroyed
- damaging present economy buildings by 60% * success (potential energy disabling)
- dropships increase maximum possible success by 5% each up to 100% (200% success total).

Success is determined by the sigmoidal curve (flat success progress is added as time goes by), when defenders arrive the remaining part of the success is multiplied by the battle effectiveness (as mentioned before - partial success, full success etc.)

During pillage attacker's command center does not appear (thus special equipment cannot be used during the mission).

Pillage run can retrieve at most 500 metal (+ 100 per added dropship). Metal is retrieved in burst after whole pillage run ends.

mex_plungered_ticks are decreased every tick when mex is operational (repaired above 80%)



### Shortly about buildings and their health

Buildings when constructed start with 0% health and fully spent resources. Then they get constructed over time reaching 100%. They become active at 80%. During resulting battles the buildings can get damaged and become inactive until repaired up to 80%. The minimum at which building health can be is 0%. If the building were to receive 49% damage below 0%, it is permanently destroyed instead.

Some unique buildings cannot be destroyed (they have destruction threshold higher than possible damage % you can achieve), and some may be easier to destroy. Some have higher max hp than 100% so they are more difficult to disable & destroy.

Flexibility remains for balance purposes. Possibility of making buildings armored for extra metal adding max hp% and increasing destruction damage treshold?

### Battle assistance: bombers, dropships, interceptors

Each individual use of the bombers/dropships in each attack has been described above. Apart from that, independent use of bombers and dropships remains. Independent spaceships attacks:
- take time to travel equal to 36 ticks per necessary planet hop from the furthest spaceport (stationing place, not necessarily spaceport).
- dropships: add 1.5 influence on neutral territory per dropship at rate consuming 1 dropship per 12 ticks when in orbit
- bombers: decrease enemy influence per 0.75 per bomber, damaging random present structures by 5%, at rate consuming 1 bomber per 12 ticks in orbit
- interceptors: destroy dropships/bombers in orbit 2 per 1 interceptor consuming all of them, or 1 iterceptor per interceptor at rate of 6 ticks, when in orbit

Having interceptors in orbit does not prevent all damage, given enough of interceptors and absence of other defenses 1/3 of dropships/bombers will still succeed. Interceptors fight other interceptors first, then dropships and bombers in equal amounts (when both present).
You can increase success of your bombing/dropship runs and mission supports by escorting them with interceptors.

All spaceships are no longer in the ether, they are stationed at their production facilities and can be destroyed with interceptors.

# AI in the picture of Planet Wars

Planet Wars should use our AI for the added complexity of the game. Brutal AI is no pushover and can be utilized to repel weak attacks.

New building is introduced - AI computer quantum uplink which represents AI of your faction. The strength of AI is proportional to the distance (lag of the connection) - represented in planet hops that you have to make. At the planet it's built on AI is Brutal, all neighbors are Hard, 2 away are Normal, then Easy and Very Easy, no beginner AI.

Each such AI center has its own commander core production facility that can be used to launch fully AI-powered battle at the enemy (with the same rules of AI strength).

It should be fairly expensive both to build and in maintenance, possibly should be limited how many can be present in faction (say, maximum 3).

All unmanned attacks (AI or chickens) have 5 times the usual time span for defense (giving more time to defend) - lore wise they are less efficient than sentients.

# Rethinking economy

# General remarks

Currently planets switch sides way too quickly. All defense/attack bonuses and base influence gains should get multiplied by at least 1/3.

Most of the mechanisms (like warpgate influence spread) can be translated onto asynchronous system counting 1 turn equal to around 250 ticks.
