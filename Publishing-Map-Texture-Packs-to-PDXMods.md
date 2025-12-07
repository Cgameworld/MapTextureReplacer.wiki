As of the 1.5.2f game patch, it's now possible to do this entirely in the vanilla editor!

Workflow:

1) Click "Environment"
<img width="300" alt="image" src="https://github.com/user-attachments/assets/c0044ee6-64aa-4608-ba47-ad0480cf7caf" />

2) In the opened panel, scroll down to terrain rendering settings and create a new terrain render settings prefab by clicking "Edit Terrain Rendering Settings".
<img width="300" alt="image" src="https://github.com/user-attachments/assets/7008ff2d-d383-4fe5-a74e-a3caa2a6f464" />

3) After configuring, save the prefab package by clicking on the three dots next to "Environment" in the workspace window and click "Share Terrain Render Settings prefab".
<img width="400" alt="image" src="https://github.com/user-attachments/assets/c5de06a5-f409-4de6-90e3-dce8f96b7de8" />

4) Name/save the asset and then build it. The last publishing step can be optionally skipped if you are not sharing to PDXMods.
5) Restart the game and then a new entry will be selectable in the mod settings ingame


***

<details>
<summary> Pre 1.5.2f Game Patch Instructions</summary>
<br>   
Here's how you can upload your own map texture pack to PDXmods by using how the Desert Map Theme was published as an example

## Folder Structure

Make a folder structure like this somewhere in your filesystem:

```
DesertMapThemeTexturePack/
├── DesertMapTheme/                          # Folder that will be uploaded to PDXMods
│   ├── Grass_BaseColor.png
│   ├── Grass_Normal.png
│   ├── Dirt_BaseColor.png
│   ├── Dirt_Normal.png
│   ├── Cliff_BaseColor.png
│   └── Cliff_Normal.png
│   └── maptextureconfig.json
├── Properties/                              # Folder with listing Configuration Files
│   ├── PublishConfiguration.xml             # PDXmods Mod Listing Properties
│   ├── icon.png                             # image with 1:1 ratio
│   ├── gallery1.jpg                         # image with 16:9 ratio
│   ├── gallery2.jpg                         # image with 16:9 ratio
│   └── gallery....jpg                       # image with 16:9 ratio
```

Note: When uploading mod listing gallery images be sure to keep them under 1MB each or add them from the paradox mods website after upload 

## PublishConfiguration.xml
Make a new PublishConfiguration.xml and paste the block below. For your own pack be sure to replace the DisplayName, ShortDescription and LongDescription with your own information

```
<Publish>
	<!--Id must be set in order to update existed mod. it is not required for publishing mod for the first time-->
	<ModId Value="" />
	<!--Name of the mod to display to players-->
	<DisplayName Value="Desert Map Theme" />
	<!--Short description of the mod-->
	<ShortDescription Value="Desert Map Theme" />
	<!--Long description of the mod. Single line or multi line. Supports minimal markdown subset-->
	<LongDescription>
Desert Map Theme texture pack for the Map Texture Replacer mod.

# Requirements
- Map Texture Replacer Mod

# Conclusion

If you like this pack be sure to leave an upvote! Thanks

Category: maptex
	</LongDescription>
	<!--Thumbnail-->
	<Thumbnail Value="Properties/icon.png" />
	<!--Screenshot, can be set multiple times-->
	<Screenshot Value="Properties/gallery1.jpg" />
	<Screenshot Value="Properties/gallery2.jpg" />
	<!--Tag, can be set multiple times-->
	<Tag Value="Code Mod" />
	<!--Link to the forum post where the mod can be discussed-->
	<ForumLink Value="" />
	<!--Version of the mod-->
	<ModVersion Value="1.0" />
	<!--Recommended version of the base game to use the mod-->
	<GameVersion Value="1.*" />
	<!--Dependency for the mod, can be set multiple times-->
	<Dependency Id="76050" />
	<!--Change log for new version. Single line or multi line. Supports minimal markdown subset-->
	<ChangeLog Value="" />
	<!--ChangeLog>
	</ChangeLog-->
	<!--External link. supported types are discord, github, youtube, twitch, x, paypal, patreon-->
	<ExternalLink Type="" Url="" />
</Publish>
```
## Paradox Account File

When the folder is set up, next make a file somewhere else on your filesystem **not inside the publishing folders** called pdx_account.txt. 

In the text file, the first line is your paradox account email and the second and last line is your paradox account password

## Manually Uploading Mod Package with the Game's Mod Publisher

Currently the game has no way in the UI to upload custom packages, nor does mods.paradoxplaza.com allow uploads so we will need to manually upload using the game's mod publisher tool.

Open up the terminal (cmd) and paste a command with this format in: 

`"$(ModPublisherFullPath)" $(ModPublisherCommand) "$(PublishConfigurationFullPath)" -l "$(PDXAccountDataFullPath)" -c "$(ContentFullPath)" -v`

Explanation:

* ModPublisherFullPath: Path to the Cities: Skylines 2 mod publisher, usually this is `C:\Program Files (x86)\Steam\steamapps\common\Cities Skylines II\Cities2_Data\StreamingAssets\~Tooling~\ModPublisher\ModPublisher.exe`
* ModPublisherCommand: Mode to publish, for new texture pack uploads use `Publish`, to update use `NewVersion`
* PublishConfigurationFullPath: Path to the PublishConfiguration.xml file in your Texture Pack
* PDXAccountDataFullPath: Path to your pdx_account.txt file
* ContentFullPath: Path to your folder with the Map Textures and maptextureconfig.json file

Example Finished Command:

```
"C:\Program Files (x86)\Steam\steamapps\common\Cities Skylines II\Cities2_Data\StreamingAssets\~Tooling~\ModPublisher\ModPublisher.exe" "Publish" "C:\Users\Cgameworld\Desktop\DesertSampleTexturePack\Properties\PublishConfiguration.xml" -l "C:\Users\Cgameworld\Documents\pdx_account.txt" -c "C:\Users\Cgameworld\Desktop\DesertSampleTexturePack\DesertMapTheme" -v
```

## Conclusion

![image](https://github.com/Cgameworld/MapTextureReplacer/assets/49973689/d68d0fa3-f0bd-4a1d-8665-96a8b7a8c84c)

If everything works right, the publisher will successfully complete and your new map texture pack should appear in PDXmods!

</details>