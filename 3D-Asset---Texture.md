**idk, but in reality, aoe3 named normal map as bump map. https://viscircle.de/what-are-the-differences-between-bump-normal-and-displacement-maps/?lang=en**
# Diffuse Texture Specification
1. Naming Rule [*meshname*_diffuse.ddt] ex: dikaHat_diffuse.ddt
2. RGB Channel = Diffuse Map
3. Alpha Channel = Define Input as Playercolor or Transparancy. If alpha not defined, will be regular diffuse map.

# Normal Map Texture Specification
1. Naming Rule [*meshname*_normal.ddt] ex: dikaHat_normal.ddt
2. RGB Channel = Normal Map
3. Alpha Channel = Glossines Map [black = not shiny, grey = middle, white = shiny]
4. Calculate Tangent Space (substance painter)
5. Normal Map Format = DirectX (Y negative)

# Texture Conversion Using AOE3ED Tool
1. Naming Rule [*filename*_*diffuse/normal*.(*texture tag*).tga] ex: dikaHat_diffuse.(0,1,1,1).tga
2. Texture Tag For Diffuse = 0,1,1,1 [best quality as possible **NEED CHECK**], 0,1,8,5 [used by Tilanus Commodor tutorial]
3. Texture Tag For Normal Map = 6,0,9,1 [used by Tilanus Commodor tutorial]
**TODO: ADD CHART FILE SIZE BASED RESOLUTION**

References:

[[1] "Advanced Texturing" by Tilanus Commodor](https://aoe3.heavengames.com/modding/tutorials/beginner/Texturing/texturing)

[[2] "How to add advanced materials to your models" by Titan Joker](https://aoe3.heavengames.com/cgi-bin/forums/display.cgi?action=ct&f=14,39215,,10)