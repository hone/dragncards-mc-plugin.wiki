# Setup

RR16: "Appendix II: Setup".

1. **Select Identities.**
    1. For prebuilt starter decks, use `Menu > Load > Load prebuilt deck > Hero Precons`.
    2. For custom decks from MarvelCDB, use `Menu > Load > Load via URL`.
    3. This will add the loaded hero's obligation into the encounter deck.
    4. Set the player count with `Menu > Number of players`. If you are multi-handing, you will use the `Sit` button in the top bar to simulate multiple players. For example, set the player count to 2 then, to load the second player's hero deck, `Sit` at the player 2 seat and load a hero deck as above.
2. **Set Hit Points.**
    1. This is automatically done by DragnCards after loading your hero deck.
    2. Your hit points are represented as a number next to the red circle in the top bar.
3. **Select First Player.**
    1. By default, DragnCards will set the first user in the game as the first player.
    2. In the top bar, click the `1st` dropdown next to the username to change the first player.
4. **Set Aside Obligations.**
    1. When loading a hero deck, the obligation is automatically added to the encounter deck.
5. **Set Aside Nemesis Sets.**
    1. When loading a hero deck, the nemesis set is automatically set aside.
    2. To view this area, click the `NEM` button to the right of the log.
6. **Shuffle Player Decks.**
    1. When loading a hero deck, this is done automatically by DragnCards.
    2. To shuffle manually, click the player deck's bar menu (<img src="https://upload.wikimedia.org/wikipedia/commons/1/1c/Octicons-three-bars.svg" width="10">) and choose `Shuffle`.
7. **Collect Tokens and Status Cards.**
    1. In DragnCards, these are handled with token hotkeys.
    2. To see a list of token hotkeys, and all other hotkeys, hold `<tab>`.
8. **Select Scenario.**
    1. DragnCards can automate a lot of scenario and encounter deck building.
    2. Go to `View > Preferences` and decide your default options.
        1. Decide if you want to `Automatically Load Standard/Expert Sets`.
            1. Customize which sets to load via the `Mode`, `Standard Set`, and `Expert Set` dropdowns.
        2. Decide if you want to `Automatically Load Required Modular Sets`.
        3. Decide if you want to `Automatically Load Recommended Modular Sets`.
    3. To load a scenario, use `Menu > Load > Load` prebuilt deck.
        1. "The Wrecking Crew"'s multi-villain setup is not possible within DragnCards.
9. **Set the Villain's Hit Points.**
    1. This is automatically done by DragnCards after loading the scenario.
    2. Villain Hit Points are displayed next to the red circle in the top bar.
10. **Create the Encounter Deck.**
    1. Depending on player preferences (see **"Select Scenario"**, above), this might already be done.
    2. If you've disabled automatic set loading, add them manually via `Menu > Load > Load` prebuilt deck.
11. **Put Setup Cards Into Play.**
    1. `TODO; Morbus doesn't know if this is automated yet.`
12. **Resolve Scenario Setup and When Revealed Abilities.**
    1. To flip a card, hover over it and use hotkey `F`.
13. **Campaign Setup.**
    1. To load campaign cards, use `Menu > Load > Load prebuilt deck > Campaign`.
    2. To view the Campaign Deck, click the `CAM` button to the right of the log.
14. **Draw Cards.**
    1. Hotkey `Shift + D` to automatically draw up to hand size.
15. **Resolve Mulligans.**
    1. To discard a card, hover over it and use hotkey `X`.
    2. Hotkey `Shift + D` to automatically draw up to hand size.
16. **Resolve Character Setup Abilities.**
    1. You will need to do these steps manually.
    2. Save the game with hotkey `Ctrl + S`.

# Round Overview

RR16: "Overview: Round Overview"

You can move to the previous/next game step using the `Up` and `Down` arrow keys.

1. **[0.0] Beginning of Round**
    1. This is a custom DragnCards game step that signals the beginning of the round.
    2. The initial game round will always be round 0, to account for the initial setup's mulligan.
        1. To start the game's first Player Phase in round 1, use hotkey `Shift + V`.
2. **[1.0] Player Phase (RR16: "Player Phase")**
    1. **[1.1] Player Turn (RR16: "Player Turn"):** _**Change form** from hero to alter-ego, or from alter-ego to hero (may only be performed once each turn). **Play** an ally, upgrade, support, or player side scheme card from hand. **Use** their alter-ego's basic recovery (if in alter-ego form) or their hero's basic attack or thwart power (if in hero form). **Use** an ally card they control in play to attack an enemy or thwart a scheme. **Trigger** an "**Action**" ability on a card in play they control, an encounter card in play, any card in play with text that allows that player to trigger its action ability, an event card in their hand (by playing that event). If the action ability is preceded by "Hero" or "Alter-Ego", the player must be in the specified form in order to trigger the ability. **Ask** another player to trigger any "Action" ability that player could trigger on their own turn._
        1. To **change form**, hover over your hero and use hotkey `F`.
        2. To discard a card, hover over it and use hotkey `X`.
        3. To **play** a card, drag it from your hand to the play area.
        4. To exhaust and/or ready a card, use hotkey `A`.
        5. To ready a card only, use hotkey `R`.
        6. To see a list of token hotkeys, and all other hotkeys, hold `<tab>`.
    2. **[1.2] End of Player Phase (RR16: "End of Player Phase")**
        1. _In player order, each player may discard any number of cards from their hand, and must discard down to their hand size if they have more cards than their hand size._
            1. To discard a card, hover over it and use hotkey `X`.
            2. Consider using `Shift + P` to automate the remaining steps.
        2. _Each player simultaneously draws up to their hand size._
            1. To automatically draw up to hand size, use hotkey `Shift + D`.
        3. _Each player simultaneously readies all of their cards._
            1. To automatically ready all your cards, use hotkey `Shift + R`.
        4. _Any effects that last "until the end of the [player] phase" end._
        5. _Resolve any "when/after the [player] phase ends" effects._
        6. Or, to automate parts of this process, use hotkey `Shift + P`.
            1. (End of player phase) DragnCards will automatically draw up to hand size.
            2. (End of player phase) DragnCards will automatically ready all of your cards.
            3. (Villain phase 2.1) DragnCards will automatically place threat on the main scheme.
3. **[2.0] Villain Phase (RR16: "Villain Phase")**
    1. **[2.1]** _Place the amount of threat indicated in the main scheme's acceleration field onto that scheme. If any acceleration icons or tokens are active, additional threat equal to the number of such icons and tokens is also placed at this time._
        1. If you used hotkey `Shift + P` to end the player phase, DragnCards automated this step.
        2. Acceleration icons are NOT accounted for with `Shift + P`. You will need to place these manually.
    2. **[2.2]** _In player order, each player resolves the following:_
        1. _The villain activates against the player. (RR16: "Activation")_
            1. _If the identity is in hero form, the villain initiates an attack (RR16: "Attack (Enemy Activation)")._
                1. _If a villain ... is attacking, give it one facedown boost card from the encounter deck._
                    1. To give a facedown boost card from the encounter deck, use hotkey `B`.
                2. _If a player wishes to defend, that player exhausts a hero or ally as the defender. If a player other than the target
player defends, the defending player becomes the target player for this attack._
                    1. To exhaust and/or ready a card, use hotkey `A`.
                3. _Resolve each of the attacking enemy's boost cards, one at a time and in the order in which they were dealt, by doing the following: a. Flip the boost card faceup; b. Resolve any "**Boost**" abilities, indicated by the star icon in the boost area. (All other abilities on the boost card are ignored.); c. Increase the attacking enemy's ATK value by one for each boost icon on the card; d. Discard the boost card; e. If the enemy has any boost cards remaining, repeat these steps with the next boost card._
                    1. To flip a card, hover over it and use hotkey `F`.
                    2. To discard a card, hover over it and use hotkey `X`.
                4. _Deal damage from the attack equal to the attacking enemy's modified ATK value, based on the following:_
                    1. _If a **hero makes a basic defense against the attack**, the amount of damage dealt is reduced by that hero's DEF value, and the remaining damage from the attack is dealt to that hero. The defending hero is considered to have been attacked. If a hero with a tough status makes a basic defense, the damage is first reduced by that hero's DEF value. If the damage is reduced to 0, the hero keeps their tough status._
                    2. _If an **ally defends** against the attack, all damage from the attack is dealt to the ally. (If the ally is defeated by the attack, additional damage does not carry over to the identity.) The defending ally is considered to have been attacked. If the defending ally leaves play prior to damage from the attack being dealt, the attack is considered to have no character defending._
                    3. _If **no character defends** against the attack, the attack is considered undefended. All damage from the attack is dealt to the character targeted by the attack. The targeted character is considered to have been attacked._
                5. _The attack finishes resolving and the following types of abilities trigger in order: a. The retaliate X keyword (if the attacked character was not defeated);  b. Forced abilities with the following triggers (in any order): "after [character] attacks [and damages/defeats] [you/an ally]...",  "after [character] is attacked...", "after [character] defends [and takes no damage]..."; c. Non-forced abilities with the triggers listed above._
                6. _These rules also apply to enemy attacks:_
                    1. _Interrupts that trigger "when [villain name] attacks" have the same timing as interrupts that trigger "when the villain initiates an attack."_
                    2. _If an enemy attack ends before damage is dealt, abilities that trigger after a character defends an attack resolve, but abilities that trigger after an enemy attacks do not._
            2. _If the identity is in alter-ego form, the villain initiates a scheme (RR16: "Scheme (Enemy Activation)")._
                1. _If a villain ... is scheming, give it one facedown boost card from the encounter deck._
                    1. To give a facedown boost card from the encounter deck, use hotkey `B`.
                2. _Resolve each of the scheming enemy's boost cards, one at a time and in the order in which they were dealt, by doing the following: a. Flip the boost card faceup; b. Resolve any "Boost" abilities, indicated by the star icon in the boost area. (All other abilities on the boost card are ignored.); c. Increase the scheming enemy's SCH value by one for each boost icon on the card; d. Discard the boost card; e. If the enemy has any boost cards remaining, repeat these steps with the next boost card._
                    1. To flip a card, hover over it and use hotkey `F`.
                    2. To discard a card, hover over it and use hotkey `X`.
                3. _Place threat on the main scheme equal to the scheming enemy's modified SCH value._
                    1. To see a list of token hotkeys, and all other hotkeys, hold `<tab>`.
        2. _Each minion engaged with the player activates against them, in the order of that player's choice._
            1. `TODO`
    3. **[2.3]** _Deal one encounter card to each player. Deal one additional card for each hazard symbol on a card in play. These additional cards are dealt in player order._
        1. To deal an encounter card facedown, use hotkey `E`.
        2. To deal an encounter card faceup, use hotkey `Shift + E`.
        3. If there are multiple encounter decks...
            1. To deal an encounter card from the second deck facedown, use hotkey `K`.
            2. To deal an encounter card from the third deck facedown, use hotkey `L`.
            3. To deal these cards faceup, use hotkeys `Shift + K` or `Shift + L`.
        4. If you are multi-handing, you will need to `Sit` in each seat before dealing an encounter card to a player.
    4. **[2.4]** _The first player reveals each of their encounter cards, one card at a time in the order in which they were dealt, resolving each card based on its card type. Each player repeats this process in player order, until no dealt encounter cards remain._
        1. To flip a card, hover over it and use hotkey `F`.
        2. To discard a card, hover over it and use hotkey `X`.
        3. If _Shadow of the Past_ is revealed, use hotkey `Shift + S` to automate the nemesis steps.
            1. DragnCards will automatically place the nemesis cards on top of the encounter deck.
            2. You'll need to shuffle the encounter deck manually. Use the bar menu (<img src="https://upload.wikimedia.org/wikipedia/commons/1/1c/Octicons-three-bars.svg" width="10">) and choose `Shuffle`.
        4. Consider using `Shift + V` to automate the remaining steps.
    5. **[2.5]** _Pass the first player token to the next clockwise player._
        1. In the top bar, click the `1st` dropdown next to the username to change the first player.
    6. **[2.6]** _Any effects that last "until the end of the [villain] phase" or "until the end of the round" end._
    7. **[2.7]** _Resolve any "when/after the [villain] phase ends" or "when/after the round ends" effects._
    8. Or, to automate parts of this process, use hotkey `Shift + V`.
       1. (Villain phase 2.5) DragnCards will automatically set the next first player.
       3. (Player phase 1.1) DragnCards will automatically start the next round in the player phase.
1. **[0.1] End of Round**
    1. This is a custom DragnCards game step that signals the end of the round.