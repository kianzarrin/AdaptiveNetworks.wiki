# Requrements: 
- Harmony
- TMPE

# Compatibility

the plan is to make it compatible with all other mods. so far I know of no incompatibilities. if you are using the Network Dump Tool, then you should use this mod in the vanilla mod. but there are plans to adapt NDT for adaptive roads.

AR (Adaptive Roads) mod does 2 things 
- Add extension flags/fields on the top of the current flags for more 
- Improve Road asset editor UI to make it easier to design roads.

# Add extension flags/properties

Nods, segments, and props get extra flags to use for more flexibility. for example, you can use TMPE flags for yield/stop props.

Segment extra flags:

![image](https://user-images.githubusercontent.com/26344691/104680044-a4662300-56f7-11eb-9e06-6f140b4800a9.png)


pavement widths can be set independently which can be used to align lanes:

![image](https://user-images.githubusercontent.com/26344691/104682293-007f7600-56fd-11eb-9f70-f651b99ae138.png)

# Road editor UI

the mod makes it easier to design roads by allowing you to do operations on props:
- save/load a group of props as a template. the template can be edited outside of CS.
- create left-hand traffic duplicate
- rotate backward
- copy props to other elevations
- show hint about what each flag does
- display a summary of prop flags on hover
- highlight hovered props

lane is highlighted when you hover over a lane:
![](https://media.discordapp.net/attachments/657190984630927384/799298518685581312/unknown.png)

prop is highlighted and a summary is displayed when you hover over prop:
![](https://media.discordapp.net/attachments/657190984630927384/799299700103708672/unknown.png)

you can perform various operations when you click over props:

![](https://media.discordapp.net/attachments/657190984630927384/799295243752177674/unknown.png?width=528&height=676)

a hint is displayed when you move the mouse over flags:

![](https://media.discordapp.net/attachments/657190984630927384/799299153951850516/unknown.png)
