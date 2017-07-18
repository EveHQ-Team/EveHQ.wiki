Our task in this case to explain in CSV-format all ship's bonuses. We will demonstrate it for a Minmatar Frigate Probe. It's ship's bonuses described as follows:

>**Minmatar Frigate bonuses (per skill level):**  
>**7.5% bonus to Core and Combat Scanner Probe strength**  
>**5% reduction in Salvager duration**  
>**Role Bonus:**  
>**5+ bonus to Relic and Data Analyzer virus strength**

So in this case we have 3 bonuses: one a role bonus that doesn't depend on a skill level and two skill level depended. We start with a role bonus.

For each bonus we need to collect this data:
1. Ship ID.
2. Is it a role or skill level depended bonus.
3. If it is a skill level depended bonus, we need the affecting skill ID.
4. Affected attribute ID.
5. What kind of attribute is affected by this bonus: item, group, category, market group etc. We will explain possible values later on in this article.
6. Affected entity (item, group, category etc.) ID or IDs.
7. Has it stack nerf.
8. Per level bonus or not. Probably the same as #3 (???).
9. Calculation type (percentage, addition, velocity etc.). We will explain possible values later on in this article.
10. Value of the bonus.
11. A short, meaningful description that will be displayed as effect name in the audit window. 

All queries executed against SQLite eve.db database you have downloaded from https://www.fuzzwork.co.uk/dump/latest. You can use an Open Source tool [SQLiteStudio](https://sqlitestudio.pl/index.rvt) from SalSoft.

## Field values accuring
### Ship ID
The common part for all bonuses is the ship type itself. We can find this pies of information in the ```invType``` table with such a query:
```sql
SELECT typeID, typeName 
FROM invTypes 
WHERE typeName="Probe"
```
In our case the result is ```ShipID 586```.

### Affected attribute ID and it's kind
Affected attribute ID is a bit cumbersome to find. You need to understand the EVE mechanics.

For instance the first Probe bonus affects both core and combat scanner probes. And a probe launcher can utilize only those 2 types of probes. So it is not an item attribute but group attribute. But you can't just find this attribute ID by information from ship's bonuses description. You need to know the attribute name or find by attribute description.

This query can help you to find the attribute ID for scanner probe strength:
```sql
SELECT dgmAttributeTypes.attributeID,
       dgmAttributeTypes.attributeName,
       dgmAttributeTypes.description,
       dgmAttributeTypes.displayName,
       eveUnits.displayName as unit
FROM dgmAttributeTypes
INNER JOIN eveUnits ON eveUnits.unitID=dgmAttributeTypes.unitID
WHERE dgmAttributeTypes.description LIKE "%probe%" and dgmAttributeTypes.published=1
```

Notice ```dgmAttributeTypes.description LIKE "%probe%"```. The result will contains 5 rows. The first field value of one of them is what we are looking for: 
<table><tr><td>1371</td><td>baseSensorStrength</td><td>This is the highest sensor strength in points for probes under the revised probing system</td><td>Base Sensor Strength</td><td>points</td></tr></table>

You can validate yourself with this query:
```sql
SELECT dgmTypeAttributes.typeID,
       invTypes.typeName,
       dgmTypeAttributes.attributeID,
       dgmAttributeTypes.attributeName,
       dgmAttributeTypes.description,
       dgmTypeAttributes.valueInt,
       dgmTypeAttributes.valueFloat
FROM dgmTypeAttributes
INNER JOIN invTypes ON invTypes.typeID=dgmTypeAttributes.typeID
INNER JOIN dgmAttributeTypes ON dgmAttributeTypes.attributeID=dgmTypeAttributes.attributeID
WHERE dgmTypeAttributes.attributeID=1371
```

### Affected entity ID and type
Affected entity type value could be one of:
* 0 - All,
* 1 - Item (ex. Shield Command Burst, Armor EM, Kinetic Missile),
* 2 - Group (ex. Remote Armor Repairer, Light Missile),
* 3 - Category (ex. Drones, Fighters),
* 4 - Market Group (ex. Small Hybrid Turret, Medium Projectile Turret),
* 5 - Skill,
* 6 - Slot,
* 7 - Attribute.

Again you need to understand mechanics of the game and the difference between these entity types. Probably in ShipBonuses.csv file you can find most of the bonuses and it's data.

How to find affected entity ID depends on it's type. By the way a bonus can touch a few entities. That means you need to find a few IDs. For ships we need only All, Item, Group, Category and Market Group entity types.

#### All
It's a pretty simple entity type. It relates to such bonuses like: Cargo Capacity, Max Velocity, Warp Speed, etc. In this case the Affected entity ID equals to Ship ID.

#### Item
For bonuses like Information Command Burst Duration we need to find the ID in ```invItems``` table because Information Command Burst is a module. There are two of them Information Command Burst I and Information Command Burst II. We need to find both.
```sql
SELECT typeID, typeName 
FROM invTypes 
WHERE typeName LIKE "%Information Command Burst%" AND published=1
```
<table>
<tr><td><b>42527</b></td><td><b>Information Command Burst I</b></td></tr>
<tr><td>43548</td><td>Information Command Burst I Blueprint</td></tr>
<tr><td><b>43554</b></td><td><b>Information Command Burst II</b></td></tr>
<tr><td>43608</td><td>Information Command Burst II Blueprint</td></tr>
</table>

#### Group
If in the bonus description we see something like "Rocket Launcher and Light Missile Launcher rate of fire" that means we should search for a Group (not a market group). Probably two groups: Rocket Launchers and Light Missile Launchers.
For the Rocket Launchers group utilize such a query:
```sql
SELECT groupID, categoryID, groupName 
FROM invGroups 
WHERE groupName LIKE "%rocket%" AND published=1
```
<table>
<tr><td>387</td><td>Rocket</td></tr>
<tr><td><b>507</b></td><td><b>Missile Launcher Rocket</b></td></tr>
<tr><td>648</td><td>Advanced Rocket</td></tr>
</table>


#### Category
For instance we have Drone Shield HP bonus. Drones and Fighters are very unique in this regard. It is a Category not a Group or Market Group.
```sql
SELECT categoryID, categoryName 
FROM invCategories 
WHERE categoryName LIKE "%drone%" AND published=1
```
<table>
<tr><td><b>18</b></td><td><b>Drone</b></td></tr>
</table>

#### Market Group
For instance if we need to find the Small Hybrid Turret Tracking bonus entity ID. There are two types of Hybrid Turrets: Blasters and Railguns. It is a Market Groups. You can use this query to invMarketGroups table:
```sql
SELECT marketGroupID, parentGroupID, marketGroupName, description 
FROM invMarketGroups 
WHERE description LIKE "%blaster%"
```
<table>
<tr><td>86</td><td>10</td><td>Hybrid Turrets</td><td>Hybrid turrets are specifically designed to house railguns and blasters.</td></tr>
<tr><td>100</td><td>11</td><td>Hybrid Charges</td><td>Charges with a plasma core designed for railguns and blasters</td></tr>
<tr><td>556</td><td>86</td><td>Blasters</td><td>Blasters fire magnetically contained balls of subatomic particles.</td></tr>
<tr><td><b>561</b></td><td><b>556</b></td><td><b>Small</b></td><td><b>Fast-tracking, low-damage blasters, for use on frigates.</b></td></tr>
<tr><td>562</td><td>556</td><td>Medium</td><td>Medium-sized blasters, for use on cruisers.</td></tr>
<tr><td>563</td><td>556</td><td>Large</td><td>Slow-tracking, high-damage blasters, for use on battleships.</td></tr>
<tr><td>771</td><td>556</td><td>Extra Large</td><td>Capital ship blasters, for use on dreadnoughts and titans.</td></tr>
<tr><td>849</td><td>100</td><td>Advanced Blaster Charges</td><td>Technologically advanced blaster ammunition.</td></tr>
<tr><td>365899</td><td>365898</td><td>Blaster Ammo Expansion Units</td><td>Blaster Ammo Expansion Units.</td></tr>
</table>

The very first cell value of the emphasized row is what we do need. The second column links to the parent Market Group. In this case the third row "Blasters". The same like we need to find the ID for Small Railguns.

### Attribute
This kind used for instance for Heat Damage Reduction for modules.

### Role or skill level depended bonus
Pretty self explanatory:
* 0 - role bonus
* 1 - skill level depended

### Affecting skill ID
For a role bonus this value is ```0```.

For a skill level depended bonus we need to find it the very same way as we have found ship ID. For our Probe's Core and Combat Scanner Probe strength bonus we can find it by the name of the skill from ship's bonuses description:
```sql
SELECT typeID, typeName 
FROM invTypes 
WHERE typeName="Minmatar Frigate"
```
<table><tr>
<td>3329</td><td>Minmatar Frigate</td></tr></table>

### Stack nerf
One of:
* 0 - None,
* 1 - Standard,
* 2 - Group,
* 3 - Group 2

For ship bonuses it's always ```0``` - no stack nerfs (???).

### Calculation type
You can understand it from a bonus description. It is on of:
* 0 - Percentage (Simply percentage variation +/-)
* 1 - Addition (For adding values)
* 2 - Difference (For resistances)
* 3 - Velocity (For AB/MWD calculations)
* 4 - Absolute (For setting values)
* 5 - Multiplier (Damage multiplier)
* 6 - AddPositive (Adding positive values only)
* 7 - AddNegative (Adding negative values only)
* 8 - Subtraction (Subtracting positive values)
* 9 - CloakedVelocity (Bonus for dealing with cloaked velocity)
* 10 - SkillLevel (Add one to the existing value)
* 11 - SkillLevelxAtt (Multiply the attribute by the skill level)
* 12 - AbsoluteMax (Set value only if higher than the existing value)
* 13 - AbsoluteMin (Set value only if lower than the existing value)
* 14 - CapBoosters (For cap and fueled shield boosters)
* 15 - ResistanceKiller (For resistance killing)
* 16 - HullResistanceKiller (For hull resistance killing)

In the Probe example, Probe Scan Strength Bonus' calculation type is Addition - ```1```. And for Salvager Cycle Time is Absolute - ```4```.

### Value of bonus
Can be grabbed from bonus description. In the Probe example, Probe Scan Strength Bonus' value is ```7,5```. From Salvager Cycle Time values is ```-5```.

### Description
A short, meaningful description that will be displayed as effect name in the audit window.

### Status
The last pies of information. This field isn't really used for ships bonuses. It will always be set to 15.

## Combining data rows
For each bonus of a ship we should write a row in ShipBonuses.csv file in such a format:

```Ship ID,Affecting Type,Affecting ID,Affected Attribute,Affected Type,Affected ID,Stack Nerf,Per Level,Calc Type,Value,Status,Description```

The recommended ship bonuses information block should look like this Probe example:
```
# Probe,,,,,,,,,,,
586,1,3329,1371,2,479,0,1,0,7.5,15,Probe Scan Strength Bonus
586,1,3329,73,4,1715,0,1,0,-5,15,Salvager Cycle Time
586,0,0,1910,4,1718,0,0,1,5,15,Data & Relic Analyzer Virus Strength
```