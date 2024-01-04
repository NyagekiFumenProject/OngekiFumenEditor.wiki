This part assumes that you have read another document: [OngekiFumianDescription](https://github.com/MikiraSora/OngekiFumianDescription)

## Audio/Cover/Music.xml
![image](https://github.com/NyagekiFumenProject/OngekiFumenEditor/assets/7549173/30ab6193-781d-4bd5-bcfe-0e373924bc11)

*Audio requires 48000hz

## Fumen
If you have already written the fumen, you can try to generate a .ogkr file. But before that, you still need to do the following steps to ensure that the generated fumen is **usable and playable**. <br>
Required steps:
* Watch the preview yourself and check if there are any objects that don’t have the correct timing.
![image](https://github.com/NyagekiFumenProject/OngekiFumenEditor/assets/7549173/91535f0d-ab26-46f7-9636-fae6dd985233)

* Open the toolbar `View`->`fumen Checker`, click `Refresh`, and check whether there are any major problems with the fumen:<br>
![image](https://github.com/NyagekiFumenProject/OngekiFumenEditor/assets/7549173/f2747b52-2324-43e9-9d04-3daf7c9c4f01)
You can try to repair the `error` items according to the situation. `InvaildConnectablePath` and `MissingEndObject` can generally be left alone (the subsequent generation steps will help us interpolate and fill in the EndObject)<br>
![image](https://github.com/NyagekiFumenProject/OngekiFumenEditor/assets/7549173/9b222ce5-c684-47f8-b627-3568955a2585)
![image](https://github.com/NyagekiFumenProject/OngekiFumenEditor/assets/7549173/3ed967ba-1f42-4359-b03b-419033d868eb)
<br>
These two really need to be repaired<br>
If the above steps are taken care of, then you can start generating. Just click on the `Ongeki`->`Generate Standard ongeki fumen` on the program toolbar.