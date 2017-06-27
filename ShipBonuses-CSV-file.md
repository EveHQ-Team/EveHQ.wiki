This file allow EveHQ to link ship effects to their targets (what will be affected and how).
It's contains 12 fields that will be described bellow.

## Field description ##
###Ship ID###

This field is simple, you can retrieve this data in the sqlite database, using the typeID column in the invtypes table.

###Affecting Type###

This field should be set to 1 if the bonus is affected by the level of a skill. It should be set to 0 if you are adding a role bonus

###Affecting ID###

if you are editing a bonus affected by the level of a skill, you must use the skill typeid. It could be retrieve in the same colum than Ship ID

###Affected Attribute###

This is the attribute this bonus will affect. it's the target's attribute ID. the following request list all attribute of an/some item(s)

   ```sql
 SELECT 
    invCategories.categoryID, 
    invGroups.groupID, 
    invTypes.typeID, 
    invTypes.description, 
    invTypes.typeName, 
    invTypes.volume, 
    --invTypes.published, 
    invTypes.marketGroupID, 
    dgmTypeAttributes.attributeID,
    dgmAttributeTypes.attributeName, 
    dgmAttributeTypes.displayName,
    dgmTypeAttributes.valueInt, 
    dgmTypeAttributes.valueFloat 
    FROM 
    ((invCategories INNER JOIN invGroups ON 
    invCategories.categoryID=invGroups.categoryID) INNER JOIN invTypes ON 
    invGroups.groupID=invTypes.groupID) 
    INNER JOIN 
    dgmTypeAttributes ON invTypes.typeID=dgmTypeAttributes.typeID 
    INNER JOIN dgmAttributeTypes ON 
    dgmTypeAttributes.attributeID=dgmAttributeTypes.attributeID 
     
    --where invTypes.typeID = 40560 
    --where invTypes.typeName like "%ametat%"
    --where invTypes.groupid =80 
    --where invTypes.marketgroupid = 717 
    --where invCategories.categoryID = 1

    ORDER BY typeName, dgmTypeAttributes.attributeID; 
```

You can filter results removing comment before the desired where statement.
For example, the abaddon resist statement affecting EM will have an affected attribute set to 267 (Armor EM Damage Resistance)

###Affected Type###

This field will define if the targets of the effects you are writing will be items groups, markets groups, item ids, etc.
See effect.vb line 116

```vb
    Public Enum HQFEffectType As Integer
        All = 0
        Item = 1
        Group = 2
        Category = 3
        MarketGroup = 4
        Skill = 5
        Slot = 6
        Attribute = 7
    End Enum
```

This field is a bit tricky as you will need to know exactly what the effect is targeting, and you will have to find out which type you have to use. You can query the invtypes table to find out this point.

###Affected ID###

You will add there ids of targets of the bonus. I must be the same 'type' as defined just before, groupid if you wrote 2, etc.
You can set multiples Ids using ; as separator, like "568;572". 568;572 match "Medium energy turrets, both short and long range). You will often see this notation for launchers and guns that are splits in many groups.

- Stack Nerf
This should be set to 1 if the item have a stack nerf, 0 in the other case.
In some rare case you will want to seperate stack nerfs (like ship speed and missiles speed), you can set another "stack group" using 2 or 3, see Effects.vb line 147

```vb
    Public Enum EffectStackType As Integer
        None = 0
        Standard = 1
        Group = 2
        Group2 = 3
    End Enum
```

###Per Level###

Should be set to 1 if the bonus you are working on is affected by a skill (not a role bonus), 0 in the opposite case

###Calc Type###

This will define the way EveHQ will calculate the bonus.Most commons are Percentage, Addition and Difference.
See Effect.vb line 127

```vb
    Public Enum EffectCalcType As Integer
        Percentage = 0 ' Simply percentage variation (+/-)
        Addition = 1 ' For adding values
        Difference = 2 ' For resistances
        Velocity = 3 ' For AB/MWD calculations
        Absolute = 4 ' For setting values
        Multiplier = 5 ' Damage multiplier
        AddPositive = 6 ' Adding positive values only
        AddNegative = 7 ' Adding negative values only
        Subtraction = 8 ' Subtracting positive values
        CloakedVelocity = 9 ' Bonus for dealing with cloaked velocity
        SkillLevel = 10 ' Add one to the existing value
        SkillLevelxAtt = 11 ' Multiply the attribute by the skill level
        AbsoluteMax = 12 ' Set value only if higher than the existing value
        AbsoluteMin = 13 ' Set value only if lower than the existing value
        CapBoosters = 14 ' For cap and fueled shield boosters
        ResistanceKiller = 15 ' For resistance killing 
        HullResistanceKiller = 16 ' For hull resistance killing 
    End Enum
```

###Value###

This is the value of the bonus, you can often just copy it from the sqlite DB, from the corresponding attribute line, using valuefloat of valueint (valuefloat has a bigger priority than valueint)

###Status###

This field isn't really used for ships bonuses. It will always be set to 15 in this file.

###Description###

A short, meaningfull description that will be displayed as effect name in the audit window. examples : 
* Drone Shield HP
* Rocket Damage - Kin
* Bulkheads CPU Need

##Practising##

To be sure you understand all this well, try to retrieve all data from the following bonus : 

	Armageddon Navy Issue,,,,,,,,,,,
	32305,1,3339,6,4,569;573,0,1,0,-10,15,Large Energy Turret Cap Use
