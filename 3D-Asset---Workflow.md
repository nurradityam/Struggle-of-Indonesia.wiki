# Maya 2019
1. Modeling+UV mapping(WARNING, AOE3 ONLY SUPPORT 0-1 UV SPACE, BEYOND THAT WILL RESULT BLACK TEXTURE!)
2. Export as single object. format OBJ
![maya-2019-obj-setting](https://drive.google.com/uc?export=view&id=1LGu3bSMsNJrqVVIHXy4z12dzJfAdn9vv)
3. Export uv map. format jpeg (just in case if somebody in the team want to do texturing using photoshop)

# 3dsmax 8
4. Import exported OBJ file (also check the UV, sometimes 3dsmax reset it)
5. Make sure model is Z-up
6. Assign shader (use "AOE3 Material Selector" shader)
7. Assign diffuse map slot, format TGA
8. Assign bumpmap slot, format TGA (if needed)
[WARNING WHEN ASSIGN MAP SLOT: AOE3 use this path relative to "art" folder, so put map inside art folder]
[DO NOT ASSIGN MAP SLOT TO TGA WITH TEXTURE TAG: because tga to ddt conversion will remove texture tag, and when map slot assigned to tga with texture tag, it will produce black texture because not found. ex: assigned map filename: dika.(0,1,1,1).tga, ddt filename: dika.ddt]

9. If you want to rotate, just modify the pivot (Hierarchy->Adjust Pivot->Affect Pivot Only)
10. Check object pivot coordinate to origin (0,0,0)
11. Export as **single object**. format GR2 **[SPECIFY SETTING, but i'm using default, check tangent normal if using normal map]**