## Getting started
To create mods you need an updated version of FFDec
- Install [JPEXS FFDec 11.3.0](https://github.com/jindrapetrik/jpexs-decompiler/releases/tag/version11.3.0)
- Update to [Custom FFDec 11.3.1](https://github.com/Farbigoz/jpexs-decompiler/releases/tag/version11.3.1)

## Guide

- Create mod folder on 'Mods\'.
- Create modified swf folder.
  
Example: ```BrawlhallaModloaderCore\Mods\ModFolder\Gfx_Dragon```

### Shape
1. Right click on shape and click on 'Export selection'  
![1](https://github.com/Farbigoz/BrawlhallaModloaderCore/blob/master/wiki/images/EportToBmlswf-shape-1.png)

2. Select export format 'BMLSWF'  
![2](https://github.com/Farbigoz/BrawlhallaModloaderCore/blob/master/wiki/images/EportToBmlswf-shape-2.png)

3. Click on ok  
![3](https://github.com/Farbigoz/BrawlhallaModloaderCore/blob/master/wiki/images/EportToBmlswf-shape-3.png)

4. Find the folder with your mod and the folder with the name of this swf file  
![4](https://github.com/Farbigoz/BrawlhallaModloaderCore/blob/master/wiki/images/EportToBmlswf-shape-4.png)  
Result: ```BrawlhallaModloaderCore\Mods\ModFolder\Gfx_Dragon\shapes\17.bmlswf```  
  
**If you replaced a shape with an image, also find the image:**
1. Find your image and export it  
![1](https://github.com/Farbigoz/BrawlhallaModloaderCore/blob/master/wiki/images/EportToBmlswf-image-1.png)

2. Select 'Export selection'  
![2](https://github.com/Farbigoz/BrawlhallaModloaderCore/blob/master/wiki/images/EportToBmlswf-image-2.png)  
Result: ```BrawlhallaModloaderCore\Mods\ModFolder\Gfx_Dragon\images\1061.bmlswf```

### Sprite, Sound, Text, Fount
(Actions are the same as for shape export)
1. Right click on sprite\sound\text\fount and click on 'Export selection'  
2. Select export format 'BMLSWF'  
3. Click on ok  
4. Find the folder with your mod and the folder with the name of this swf file  
Sprite: ```BrawlhallaModloaderCore\Mods\ModFolder\SWF_FILE_NAME\sprite\SPRITE_ID.bmlswf```  
Sound: ```BrawlhallaModloaderCore\Mods\ModFolder\SWF_FILE_NAME\sound\SOUND_ID.bmlswf```  
Text: ```BrawlhallaModloaderCore\Mods\ModFolder\SWF_FILE_NAME\text\TEXT_ID.bmlswf```  
Fount: ```BrawlhallaModloaderCore\Mods\ModFolder\SWF_FILE_NAME\fount\FOUNT_ID.bmlswf```  

### Script
1. Right click on script and click on 'Export selection'  
![1](https://github.com/Farbigoz/BrawlhallaModloaderCore/blob/master/wiki/images/ExportScript-1.png)
 
2. Select export format 'ActionScript'  
![2](https://github.com/Farbigoz/BrawlhallaModloaderCore/blob/master/wiki/images/ExportScript-2.png)

3. Find the folder with your mod and the folder with the name of this swf file  
![3](https://github.com/Farbigoz/BrawlhallaModloaderCore/blob/master/wiki/images/ExportScript-3.png)  
Result: ```BrawlhallaModloaderCore\Mods\ModFolder\Gfx_Dragon\sripts\a_Jaw_Dragon.as```  


### Modifying files (.png, .jpg, .mp3)
- Create a folder with any name in your mod  
```Mods\ModFolder\Backgrounds```
- Copy the modified file to this folder  
```Mods\ModFolder\Backgrounds\BG_Stadium.jpg```  
  
![1](https://github.com/Farbigoz/BrawlhallaModloaderCore/blob/master/wiki/images/Modified-bg-1.png)  
  
- When building the mod, these files will be packed in a pack.zip

## Build mod
```python
import core

mod = mod.ModBuilder("ModFolder")
mod.setConfiguration(gameVersion='4.08', modName="ModName!", modAuthor="AuthorName!") #'modVersion, modDescription, modTags, modPreview, modId, authorId' for GUI edition
mod.build()  
```  
**If you are going to publish a mod, then you need to delete all folders inside your mod.**  
![1](https://github.com/Farbigoz/BrawlhallaModloaderCore/blob/master/wiki/images/Result-1.png)  