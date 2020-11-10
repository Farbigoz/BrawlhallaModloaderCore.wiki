## Getting started
To create mods you need an updated version of FFDec
- Install [JPEXS FFDec 11.3.0](https://github.com/jindrapetrik/jpexs-decompiler/releases/tag/version11.3.0)
- Update to [Custom FFDec 11.3.1](https://github.com/Farbigoz/jpexs-decompiler/releases/tag/version11.3.1)

## Guide

- Create mod folder on 'Mods\'.
- Create modified swf folder.
  
Example: ```BrawlhallaModloaderCore\Mods\ModFolder\Gfx_Dragon```

### Export Shape
1. ![1](https://github.com/Farbigoz/BrawlhallaModloaderCore/blob/master/wiki/images/EportToBmlswf-1.png)
2. ![2](https://github.com/Farbigoz/BrawlhallaModloaderCore/blob/master/wiki/images/EportToBmlswf-2.png)
3. ![3](https://github.com/Farbigoz/BrawlhallaModloaderCore/blob/master/wiki/images/EportToBmlswf-3.png)
4. ![4](https://github.com/Farbigoz/BrawlhallaModloaderCore/blob/master/wiki/images/EportToBmlswf-4.png)  
Result: ```BrawlhallaModloaderCore\Mods\ModsFolder\Gfx_Dragon\shapes\17.bmlswf```  
**If you replaced a shape with an image:**
1. ![1](https://github.com/Farbigoz/BrawlhallaModloaderCore/blob/master/wiki/images/EportToBmlswf-5.png)
2. ![1](https://github.com/Farbigoz/BrawlhallaModloaderCore/blob/master/wiki/images/EportToBmlswf-6.png)  
Result: ```BrawlhallaModloaderCore\Mods\ModsFolder\Gfx_Dragon\images\1061.bmlswf```

### Modified files (.png, .jpg, .mp3)
- Create a folder with any name in your mod  
```ModsFolder\Backgrounds```
- Copy the modified file to this folder  
```ModsFolder\Backgrounds\BG_Stadium.jpg```  
![1](https://github.com/Farbigoz/BrawlhallaModloaderCore/blob/master/wiki/images/EportToBmlswf-8.png)  
- When building the mod, these files will be packed in a pack.zip

## Build mod
```python
import core

mod = mod.ModBuilder("ModFolder")
mod.setConfiguration(gameVersion='4.08', modName="ModName!", modAuthor="AuthorName!") #'modVersion, modDescription, modTags, modPreview, modId, authorId' for GUI edition
mod.build()  
```  
**If you are going to publish a mod, then you need to delete all folders inside your mod.**  
![1](https://github.com/Farbigoz/BrawlhallaModloaderCore/blob/master/wiki/images/EportToBmlswf-7.png)  