Placeholder with random info.

### Units

#### Members (extra)

While units can effectively be viewed as blocks, separating out soldiers could add to the game.

Thoughts:

* Units fight through unit-members, they have facing, melee-range, and exhaustion
* Act as targets for AoE, spacing as a unit parameter
* Command members represented in unit
* Simulates tiring out units better, outnumbering has an advantage
  * have to rotate members only after minutes of melee combat
* Variation in casualty level and unit consistency
* Spacing would be affected by movement speed, and unit training

Casualties include dead. downed and wounded:
* Dead - drop equipment and get in the way
* Downed - drop equipment, can't move, get in the way and can be killed or recovered, if recovered become wounded instead
* Wounded - can walk self to safety, might drop equipment, can continue fighting with reduced effectiveness

Unit Composition/Description

* Provided by factions
* Includes members, equipment, possible formation, stats, and options
* Can be homogeneous or heterogeneous
* Can be organized or unorganized, facing penalties

Locations

* Rigid tray with embedded members
  * Dead or downed down members? Drop, fix, slow, or move back?
* Squares vs hex tiling. Hex can be denser, should use to denote loose
  * Hex better at movement, Helpful if super huge?
  * Hex is more dense if min spacing is constant

Weapons

* Spears, thin triangles, swords ares less directional
* Turn speed? Makes important, determine multi-rank junk

Spacing

* More space, easier movement, hex specifically adds front space and flanks
* less spaces improved attack coverage, additional defense/attack boost?
* Space choices determined by training? Tight, open, loose?

Direction

Unit without unified direction can't march, only re-position.

#### Logistics (extra)

Want to go above and beyond games like total war, supply-lines should be important.
The goal is make encirclement's more dangerous, provide an advantage to smaller well-supplied troops, and to disadvantage widely space troops.

Thoughts:

* Ammo is finite
* Equipment can be lost or broken
* Units require water
* Supply-lines provide ammo, equipment, and water
* Non-combat support troops are important:
  * Couriers
  * Helpers to remove dead, treat wounded, and clear ground of debris
  * Pack animals and supplies

#### Unit Ideas

* Armored necromancer in back, herding zombie horde, if you kill the necromancer the horde falls apart
* Pavase front-line, pike second, than guns
* Wagon with a bunch of guns firing out the sides

### Combat

Goals:

* avoid hidden stats
* armor
  * Strength helps counter
  * armor piercing is hard counter
* Ray-trace weapons, i.e., cannons
  * deals with friendly fire and makes formation density important
* Actions take time
* AoE, ditto with ray-trace possibility for monsters?
  * Avoidable vs unavoidable, swipe vs cannon
  * Sequential vs simultaneous, cannon vs explosion

Stats:

* Morale, vigor, short-term fatigue
* basic attack/defense stats, %
* vertical and horizontal size classes, S, M, L

Wounding:

* Impacts performance
* Allow for impossible to kill match-ups

Ranged Attacks

* Elevation abstraction
* Can volley, certain weapons can area select
* Direct fire

Equipment Ideas

* Shields shouldn't provide much benefit to the already heavily armored
  * Classically, shield would just get in way further reduce mobility
* Ranged weapons
  * crossbows, good range and accuracy, slow fire rate
  * bow, medium range and accuracy, fast fire rate
  * gun, bad range and accuracy, slow but armor piercing
* Ultimately determined by narrative

Targeting Ideas

* Individuals target either world-coordinates, unit, individual, or an individual's zone
  * Individuals within unit performs secondary targeting derived from unit target
  * Individuals can only target other individuals and their zones if within certain accuracy and ranges
  * If not individual targeting, than using path or probabilistic attack
  * Can center area attack on individual if targeting allows
* If targeting individual, then probability
  * Zone choice depends upon training and weapon? (i.e., 20% Head 60% Body, not going to target legs with spear)
  * Examples:
    * Arrow targeting individual
    * Arrow targeting head
    * Sword to face
* Path can be chosen through distribution, but path itself is deterministic
* Path Attacks:
  * Follow deterministic path, shapes are populated on it for each time point if finite speed
  * Path can be a single point, making a point attack
  * Can still have procession of shapes at point?
  * Speed can be infinite, creating a single shape along path
  * Shapes can have no area, essentially attack what path intercepts
  * Ability to avoid or block depends upon speed of attack and available telegraphing
  * All zones covered are hit by attack
  * Procession can conditionally end
  * Can have origin, AKA source direction, can only block if origin exists
* Zones (Could be too far into simulation land here):
  * Tagged: Mobility, Manipulation, Awareness, Vulnerable, Critical
  * Surface area and coverage?
  * Height ranges?
  * Depends on stance and bearing AKA aspect, could interpolate between cardinal aspects
  * Armor per zone
  * Shields can cover certain zones in certain stances (i.e., on back, held above head, in front)
  * Parry could cover certain zones
* Deflection v Absorption IRT defense
  * Deflected attack low chance of doing anything bad
  * Parry and curved armor adds deflection
  * absorption, taking hit directly, reduces affects of attack 
    * Blunt absorption == padding
    * Piercing absorption == plating
  * Weapons with piercing to bludgeoning ratio?
  * Armor with padding to plating ratio?
  * If it goes through plating, piercing counts more otherwise less
  * Bludgeoning always counts the same