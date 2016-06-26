### Commands

| Commands  	| Description                                 	|
|-----------	|---------------------------------------------	|
| moveset   	| Get a pokemon's moveset by generation(1-6). 	|
| location  	| Get a pokemon's catch location.             	|
| stats     	| Get a pokemon's base stats.                 	|
| pokemon   	| Get a pokemon's pokedex info.               	|
| item      	| Get a description of an item.               	|
| evolution 	| Show a pokemon's evolution chain            	|
_Commands should start with the prefix **pokedex** or **dex**_

---
###*Exceptions*
When searching for nidorans use ```nidoran-m``` for Male and ```nidoran-f``` for females
Also if an item has two words, I.E. (super potion, poke ball, super rod) write a hyphen for space like this:  
```super-potion, poke-ball, super-rod.```

####Pokemon

```<p>pokedex pokemon pikachu``` 
 
**Sample Output:**  

    Pokedex     Data
    National №  025
    Type        Electric
    Species     Mouse Pokémon
    Height      1′4″ (0.41m)
    Weight      13.2 lbs (6.0 kg)
    Abilities   StaticLightning Rod (hidden ability)
    Local №     025 (Red,Blue,Yellow,FireRed,LeafGreen)022 (Gold,Silver,Crystal)156 (Ruby,Sapphire,Emerald)104  
    (Diamond,Pearl)104 (Platinum)022 (HeartGold,SoulSilver)036 (X,Y)163 (Omega Ruby,Alpha Sapphire)

![](http://img.pokemondb.net/artwork/pikachu.jpg)

####Moveset
  
```<p>pokedex moveset IV charmander``` or ```<p>pokedex moveset 4 charmander```  
 
**Sample Output:**  

     Level  Moves       Type    Category    Power      Accuracy
    ----  -----------  -------  ----------  -------  ----------
      1  Growl         Normal  Status      -               100
      1  Scratch       Normal  Physical    40              100
      7  Ember         Fire    Special     40              100
     10  Smokescreen   Normal  Status      -               100
     16  Dragon Rage   Dragon  Special     -               100
     19  Scary Face    Normal  Status      -               100
     25  Fire Fang     Fire    Physical    65               95
     28  Slash         Normal  Physical    70              100
     34  Flamethrower  Fire    Special     90              100
     37  Fire Spin     Fire    Special     35               85

### Evolution

```<p>pokedex evolution pidgey``` 
 
**Sample Output:**  

    #016PidgeyNormal · Flying

    →
            (Level 18)
    
    #017PidgeottoNormal · Flying

    →
            (Level 36)
    
    #018PidgeotNormal · Flying

### Stats

```<p>pokedex stats mankey```
  
**Sample Output:**

    Stat      Base    Min    Max
    ------  ------  -----  -----
    HP          40    190    284
    Def         80    148    284
    ATK         35     67    185
    Sp.Atk      35     67    185
    Sp.Def      45     85    207
    Speed       70    130    262

### Location

```<p>pokedex location oddish``` 
 
**Sample Output:**  

    Game Version              Location
    ------------------------  ----------------------------------------------------------------------------------------
    RedBlue                   Route 5, 6, 7, 12, 13, 14, 15, 24, 25
    Yellow                    Route 12, 13, 14, 15, 24, 25
    GoldSilver                Route 5, 6, 24, 25, Ilex Forest
    Crystal                   Route 24, 25, Ilex Forest
    RubySapphire              Route 110, 117, 119, 120, 121, 123, Safari Zone
    FireRedLeafGreen          Route 5, 6, 7, 12, 13, 14, 15, 24, 25, Berry Forest, Bond Bridge, Cape Brink, Water Path
    Emerald                   Route 110, 117, 119, 120, 121, 123, Safari Zone
    DiamondPearl              Route 229, 230
    Platinum                  Route 224, 230
    HeartGoldSoulSilver       Route 5, 6, 24, 25, Ilex Forest
    BlackWhite                White Forest
    XY                        Route 6 (Palais Lane)
    Omega RubyAlpha Sapphire  Route 110, 117, 119, 120, Safari Zone

### Item

```<p>pokedex item master-ball```  

**Sample Output:**
    The best Ball with the ultimate level of performance. It will catch any wild Pokémon without fail.   
