# HSD - HAL Sysdolphin

![HAL Sysdolphin](https://i.imgur.com/cenJLPP.png)

Melee was built on the HAL sysdolphin engine, or HSD for short. Developed in secret, the aim was to produce working development-kits for developers before Nintendo had done so themselves. It took the Yamanashi studio about three weeks to create. More information can be found [here](https://www.hallab.co.jp/eng/works/detail/002774/).

From here on out, I will be referring to the "Melee engine" as HSD.

## HSD Objects

HSD has many object types. Nearly everything in the game is built on and using these objects. For the purpose of Training Mode, not all object types are needed. I will be describing the relevant ones below.

### GObj - General Object
The GObj is the most fundamental object in HSD. It can be seen as the "building block" of HSD. Below will detail the different types of data a GObj contains.

| Value | Description |
| ---- | ----------- |
| `entity_class` | The major classification of the object. GObj's can be looked up/iterated through via linked lists. There exists one list for every `entitiy class`. |
| `value` | description. |
| `value` | description. |
| `value` | description. |

Creating a GObj will insert it into the process queue, which will make the game update it once every frame. With the most basic implementation, GObj's can only execute a per-frame callback and contain a pointer to a data allocation. It is also important to note that GObj's are self contained and upon being updated, only have access to it's own data. Therefore it is important to give a GObj everything it needs upon initialization. 



# Melee 

This section will contain details related to how the "fight engine" is structured. The "fight engine" refers to the game scene where matches occur.