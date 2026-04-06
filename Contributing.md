# Quests

The format of the quests is
`/quests/[quest giver]/[quest index].json`
in this file you can then specify:
* a **name**
* a **desc**ription
* **cond**itions
* **rew**ards

theres multiple possible conditions and rewards right now, such as
* **kill** - quests where you have to kill a specific entity
* **mark** - quests where a marker is used at a specific location
* **collect** - quests where you have to return a specific item to the quest giver



# Items

The format of the items is
`/items/[vanilla item name].json`
in this file you an then specify:
* a **name**
* a way to **craft**
  1. at a **station**
  2. with a **time** required in seconds
  3. for a **price** of the recipe, also with vanilla item names
  4. the returned **amount**
  5. the applied **enchantments**
* a way to **buy**
  1. at a **npc**
  2. with a minimum **rep**utation
  3. for a **price**, also with vanilla item names
  4. the returned **amount**
  5. the applied **enchantments**