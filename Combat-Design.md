Alright, so my idea for the combat is that it’s like a real stripped-down version of SMT combat. You can have a companion, but they can only do a few simple things, kind of like in Paper Mario. Turn order just alternates between the player and the enemy. But it does have the press turn thing, where you get extra opportunities to act by exploiting enemy weaknesses.

To that end, you won’t ever fight very many enemies at once, let’s say like a maximum of... five. For the most part, it’ll only be one or two at a time, and only in rare extra-tough fights will you have to face more.

* Combat flow will be like:
* Start Turn
* Choose Broad Option
  * Fight
  * Flee
  * Partner Swap
* Player Action
  * Attack
  * Skill
  * Item
  * Defend
* Partner Action
  * Attack
  * Skill
* Execute Player Actions
  * IF weakness is hit on ANY enemy from ANY action, repeat from Start Turn
  * Check if the last enemy was killed, and if so: end battle!
  * ELSE move on
* Enemy Turn Start
* AI Picks Enemy Actions
* Execute Enemy Actions
  * IF weakness is hit, repeat from Enemy Turn Start
  * ELSE move on
* Repeat from Start Turn

I’d like to keep the logic of damage and defense pretty straightforward, maybe fudge it a little in the formulas to keep things interesting. My initial idea is just... attack - defense = damage taken. Real straightforward. No percentages, no vague formulae, nothing like that. Could just do like different damage types, and have defense values be very high right from the start.

So like, early on you become basically immune to physical harm, but then have to deal with magic and psychic and elemental and whatnot. Get into conceptual forms of damage. That’d be fun.

I don’t want battles to drag on. They should finish within a few turns. But that’s a matter of balancing numbers once all the mechanics are in place.

Skills will cost MP to use. Yes, all of them, it stands for Mental Points, referring to the mental effort required to utilize specialized skills in combat. These will be harder to restore than HP.
