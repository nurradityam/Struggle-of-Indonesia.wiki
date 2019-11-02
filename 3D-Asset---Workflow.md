# Maya 
1. Modeling+UV mapping
2. Export as single object. format OBJ **[SPECIFY SETTING]**
3. Export uv map. format jpeg (just in case if somebody in the team want to do texturing using photoshop)

# 3dsmax 8
4. Import exported OBJ file
5. Assign shader (use "AOE3 Material Selector" shader)
6. Assign diffuse map slot, format TGA [WARNING: AOE3 use this path relative to "art" folder, so put map inside art folder]
7. Assign bumpmap slot, format TGA (if needed) [WARNING: AOE3 use this path relative to "art" folder, so put map inside art folder]
8. If you want to rotate, just modify the pivot (Hierarchy->Adjust Pivot->Affect Pivot Only)
9. Check object pivot coordinate to origin (0,0,0)
10. Export as **single object**. format GR2 **[SPECIFY SETTING, but i'm using default]**