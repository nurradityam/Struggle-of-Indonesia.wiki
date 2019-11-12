**idk, but in reality, aoe named normal map as bump map . https://viscircle.de/what-are-the-differences-between-bump-normal-and-displacement-maps/?lang=en**
# Diffuse Texture Specification
1. Naming Rule [*filename*_diffuse.ddt] ex: dika_diffuse.ddt
2. RGB Channel = Diffuse Map
3. Alpha Channel = Playercolor/Transparancy/bumpspec/fake transparancy+no bump.
If alpha not defined, will be regular diffuse map.

# Normal Map Texture Specification
1. Naming Rule [*filename*_normal.ddt] ex: dika_normal.ddt
2. RGB Channel = normal map
3. Alpha Channel = Glossines Map [black = not shiny, grey = middle, white = shiny]
4. Calculate Tangent Space (substance painter) **NEED CHECK** [https://aoe3.heavengames.com/cgi-bin/forums/display.cgi?action=ct&f=14,39215,,10]
5. Normal Map Format = DirectX (Y negative) **NEED CHECK, USE INGAME SHADER TEST OBJECT**

# Texture Conversion
1. Naming Rule [*filename*_*diffuse/normal*.(*texture tag*).tga] ex: dika_diffuse.(0,1,1,1).tga
2. Texture Tag For Diffuse = 0,1,1,1 [best quality as possible **NEED CHECK**], 0,1,8,5 [used by Tilanus Commodor tutorial]
3. Texture Tag For Normal Map = 6,0,9,1 [used by Tilanus Commodor tutorial], 6,1,9,1 [used by ingame shader test object, i usually use this]
**ADD CHART FILE SIZE BASED RESOLUTION**

ref:
http://aoe3.heavengames.com/modding/tutorials/beginner/Texturing/texturing