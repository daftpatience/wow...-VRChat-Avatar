# FORMATTING A CLASSIC WOW AVATAR FOR VRCHAT
--------- struggled through by daftpatience  --------  
------------------ for the blackwing guard! ---------  


things to get:

- [warcraft model viewer](https://wowmodelviewer.net/download/)

- [Blender 5.1 or 5.2](https://download.blender.org/release/)
- [CATS blender plugin 5.2.1.0](https://git.neoneko.org/NeoNeko/Cats-Blender-Plugin#install)

- [VRChat Creator Companion](https://creators.vrchat.com/sdk/)
- Unity (follow steps during VCC install for this)

-------------------------
# 🧙‍♂️ WMV PHASE 💾

- make your character in WMV! i didnt do this myself so i cant say anything helpful. [murog linked this tut](https://blenderartists.org/t/quick-tutorial-how-to-export-world-of-warcraft-assets-to-render-with-cycles/531730)

- export your avatar as a `wavefront obj` file.
- if you want to have multiple toggleable outfits, then first export only your avatar in underwear or no clothes at all as the base body (otherwise you'll be missing parts, like legs under skirts. that's fine if you don't want them to clip but it's more work to put them back later.)
- you can do multiple hairstyles but for our simple purposes they're tied to the outfit that goes with them.
- export every variant you want. sort out and rename the textures for each part so that organizing those materials in unity isnt a nightmare later.
- you can also do weapons and props, but you'll have to set them aside for later in the guide.

specific fun one that i recommend: make a variant of your avatar that is dressed kinda ghostly. (later i will go over making a dead avatar but we need a custom outfit slot for it. i couldn't figure out how to overlay one shader onto another and this is 2nd best.)

all base body textures should be named something like:

	base_body.tga
	base_hair.tga
	etc.

and all clothing textures should be named grouped something like:

	party_body.tga
	party_shoulder.tga
	party_helm.tga
	party_cape.tga

	dead_body.tga
	dead_shoulder.tga
	dead_helm.tga

	fishing_body.tga
	fishing_shoulder.tga
	fishing_helm.tga

etc. etc. etc. whatever you call your outfits as long as theyre nicely grouped youre good.

-------------------------
# 🧡 BLENDER PHASE 😇

don't forget to get [CATS blender plugin!](https://git.neoneko.org/NeoNeko/Cats-Blender-Plugin#install)  
it will help immensely with the armature and weight painting later.

## AVATAR PREP

- in a new blender file, drag in the body obj &  hit import. some textures may be missing, this is ok
- name the object in the collection to something suitable (BASE or BODY or something. then when you do outfits later name those after the outfit etc etc. if you dont name these clearly now you will hate doing unity stuff later)
- go to **edit mode** (select the object and hit `tab`)
- hit `A` (select all) then right click & hit `> merge by distance` (this cleans up a lot of messy verts)
- toggle `face orientation` in the overlays tab (upper right dropdown menu with two eclipsing circles). the INSIDE of the model should be red. if any faces are not, go to `mesh > normals > recalculate outside`, then select any stragglers in face select mode and do `mesh > normals > flip`.
- go to `material properties > surface > base colour` and set it to image texture by clicking the little dot (and select the right .tga) rename these materials for clarity (renaming everything might feel like overkill but UNITY HATES YOU AND YOUR FAMILY so making anything easier now is gonna save you later)
- `object data properties > geometry data > clear custom normals data` (this is VITAL for aesthetic reasons)


**for any textures with transparency (usually hair):**
- switch to **shading** tab
- find hair texture node
- attach alpha from that to the principled BSDF(or whatever shader you are using) node's alpha
- if you only want one hairstyle and exported that on the base, skip ahead to [separating the hair from the head](#separating-the-hair-from-the-head) before coming back to do the armature.



## BASE BODY ARMATURE & WEIGHTS

any VRChat avatar tutorial about adding armatures should work here.
tutorials should be VRChat avatar specific, as unity/vrchat requires certain bones with certain names. you can also try using auto rigging tools like rigify (riggify?) but make sure to compare to [VRC Rig Requirements](https://creators.vrchat.com/avatars/rig-requirements/)

![graphic of the usual vrchat armature setup](/cgtyphoon-vrc-armature.jpg)
(note that you do want your hands rigged too, this ref img is just for the big stuff)

the tutorial i've used is rainhet chaneru's:
- [armature](https://www.youtube.com/watch?v=2QkgqsRyRMo) [see notes](#WoW-specific-rigging)
- [weight painting](https://www.youtube.com/watch?v=_PB-H7t0kHI)  
she has a whole guide series about making avatars from scratch that is one of the more thorough ones out there. not every bit is relevant to our needs here (there's no need to delete half the avi and mirror it, or to remove the head. many wow models are not symmetrical in the first place and this can cause issues)

### WoW specific rigging
- your avi won't be exported in a tpose. this is okay, it's just fiddly to work around. you may want to make use of `H` (hide) and `alt-H` (unhide) on parts of the mesh in edit mode while you work on parts like the hands.
- depending on your race you may not have as many fingers. vrchat requires the thumb, index, and middle, so it's okay to omit the ring and pinky finger if needed.
- the rainhet tutorial gives two bones per eye, which isn't required here. you just need one horizontal bone (like the first one she adds), the base of which should sit where you imagine the back of the eyesocket is. much shallower/smaller than the big anime eyes in the tutorial! also, the eyeball itsself is just a texture, so the only part we can move around is the pupil. you may need to adjust it's position so it only clips into the head where you want it to.
- keep in mind that the mesh is only going to be able to pivot where there are edge loops. it's less important on higher poly parts and models, but for the really low poly bits like fingers and hair, it makes a huge difference.
![example of the bones aligning with edges](/rig_hinges.png)

IF you want any physbones (wavy hair, clothing bits, boob jiggle, etc.) you can add bones at this stage.  
do the same parent > keep offset thing and attach them to appropriate anchors. cape > chest, skirt > hips, hair > head, etc. if you have multiple outfits that can fit the same bones, make sure to weight paint them properly.



## PREPPING OUTFITS AND HAIR

- **go back to object mode.** hide your base avatar for now & repeat all AVATAR PREP steps for dressed avatars you exported earlier. it may be easier to do one of these at a time, so proceed to:


### separating the hair from the head:

- in **edit mode** go to `material properties`, click on hair material & click the select button
  (this will select all faces that use the texture)
- if you only want one hairstyle on the base body: hit `Y` (split) to split the hair from the head without separating it.
  (this will be useful for blendshapes to hide it under hats etc.)
- if you have multiple hairstyles *don't* split it. just select the material and proceed:



### isolating clothing/accessories:

-select all accessory materials using the same method as selecting the hair
  (shoulderpads, capes, helms, etc.)
- carefully select all faces that aren't the same as the base body. everything but the base body should be selected
  (tabbards, skirts, wide sleeves, boot cuffs, etc. you can toggle visibility of the base body to compare)
- hit `ctrl+I` to invert selection
- hit `del > faces` to delete all the redundant body parts. some of the outfit will go away, this is okay! we are going to make a toggle later to change the texture of the base body to match each outfit. that way there's no clipping outfit layers against *most* of the body, at least.
- for now if you want to view the base body with the right textures in blender, select the base body & go to the material properties tab:
  - hit the `+` to add a new material
  - hit the browse button (little checkered ball with a dropdown) & link the existing outfit material
  - click on the base body material & hit the `select` button
  - click on the outfit material & hit `assign`
(i'm often flipping between outfits and doing this to check stuff as i go)

(if you have weapons and want them to be toggleable separately from the outfits later, separate those individually. these don't need any more work done until waaaay later, so just hide them for now.)



### parenting outfit objects to the base armature

- `modifier properties > add modifier > deform > armature`
- select your armature in the modifier's object window there
- in scene collection, drag outfit object over the armature, hold shift & drop to parent it to the armature. now the outfit is ready to weight paint.



## VISEMES, SHAPEKEYS/BLENDSHAPES

visemes are the mouth shapes that VRChat uses to make your avi talk. these are made with blendshapes/shapekeys, and they deform the mesh in little saved poses without ruining the base model. you can also use shapekeys to make other parts of the mesh move, which you can later turn into a toggle or a part of a toggle in unity. things like smushing the hair inside a helmet, or facial expressions.

technically visemes aren't necessary. if you make a single jaw bone parented to you head armature and weight paint it only to the jaw area (so that it doesn't snag the upper lip) you can tell unity to use that later for a basic jaw flap talking animation.

- [viseme/shapekey tutorial](https://www.youtube.com/watch?v=8hCXeUSisFU&t=1489s)
(she doesn't go over every viseme, but the setup info is good. HIGHLY recommend just grabbing a mirror and referencing your own face!)(also, it starts with a blinking pose, but WoW characters just have a funny little eyelid texture that blips in, so feel free to mess around to make a blink blendshape that you like however you want. you could take the blinking texture and blip it out, or do what Murog did and manipulate the verts on the actual head mesh!)
- [list of VRChat required visemes](https://wiki.vrchat.com/wiki/Visemes) note that unity prefers `i`, `o`, and `u`, to be named `ih`, `oh`, and `ou`, or you'll have to manually assign those later.




## EXPORTING AVATAR

MAKE SURE you're COMPLETELY HAPPY with all this before moving on! Unity is not as friendly as blender about making alterations.

- ensure all outfit layers are visible.
- ensure body texture is assigned to your nude/underwear base.
- `file > export > FBX`
-  under Transform, set `Up` to `Y Up`, and `Forward` to `-Z Forward`
- ENSURE the applied scaling is `FBX ALL` and not whatever it's defaulted to. if you dont do this unity will pretend everything is cool right until youre almost done and then it will throw your whole project in the garbage

name that fbx file something very clear so it's easy to find.

(if you have any weapons, export those individually to their own FBX files with the same settings. you can select them and then choose `selected only` while exporting so it isn't the whole file. make sure each weapon is exported on it's own.)



-------------------------
# 🔪 UNITY PHASE 👿

welcome to hell... i'm much less confident in unity. i'll list everything i did... hopefully it all works.
good luck 😭

the [rainhet tutorial](www.youtube.com/watch?v=7MDyVTpxW8) has much of this if you need visuals. it's not as specific to our purposes and it's an outdated VCC install process so be sure to follow along with what's written here first and foremost!


## VCC SETUP

once you have the VRChat Creator Companion, follow all the settings in there and it should walk you through getting a compatible version of unity installed as well. make sure you have all these packages/prefabs installed with VCC (just find `Add to VCC` button and it'll do the rest):

- [vrcfury](https://vrcfury.com/download) (for making toggles)
- [poiyomi toon](https://www.poiyomi.com/) (for shaders)
- Gesture Manager (already should be in VCC)(for testing menus)
- [Easy Expressions Manager](https://embercat.gumroad.com/l/VRCHATEASYEX) (optional but what a lifesaver if you're adding more prefabs like gogoloco and syncdances and stuff. lets you reorganize your radial menu easily)

everytime you start an avatar project it'll show you packages you can toggle + on. make sure these ones are added!

most of these, once installed and added to a project, will live under the `Tools` menu in unity. you can even add things to the project while it's open if you go back to the VCC window.


## AVATAR IMPORT/SETUP

- start a 2022 avatar project and add the prefabs mentioned above (vrcfury, poiyomi toon, easy expressions manager) as well as avatars 3.0 manager. you don't need any of the other selectable options for this setup, but adding any more won't break anything.
- wait for unity to open. the first launch is always the longest wait.
- drag your FBX into the **project** panel assets folder.
- drag the imported FBX into the **hierarchy** panel.
- back in the **project** panel's assets folder, select the FBX.
- now we look at the **inspector** panel. (at any time, you can lock 🔒 or unlock 🔓 this window from the top right icon, so that it stays on what you want to be looking at while you click around.)
- in the *model* tab, check `Legacy Blend Shape Normals` on and apply.
- in the *rig* tab, change animation type to `Humanoid` and apply.
- in the *materials* tab, change location to Use `External Materials` and apply. this will make a materials folder in your assets.
- in the materials folder, `right click > create > folder` name it Textures

- drag ALL your textures into that folder. if everything was named correctly, the textures should automatically apply. if not, we will apply them where they belong later.


## CONFIGURING RIG

- select avatar FBX in **project** panel assets folder and look at the **inspector**.
- in the *rig* tab, hit `Configure...` (it may prompt you to save.)
- inspect all the bones (there are little buttons to see the head and hands and stuff) for any mismatched connections. If you named everything carefully, it should all be good but errors can happen. eg. i had to assign the chest.
- it's okay if your avatar doesn't have the same amt or kinds of bones as unity shows available to assign. many wow models do not have all 5 fingers, and you might have more due to physbones - they don't need to be assigned. [check VRC creator companion for the absolutely necessary ones.](https://creators.vrchat.com/avatars/rig-requirements/)
- IMPORTANTLY: the `upper chest` and the `jaw` bone should NOT be connected. if they are the avatar will move weird and their mouth will be wide open all the time for some reason. (the jaw will still work for talking when it is disconnected from the rig like this.)
- make sure to hit apply and then done to save those edits and get out of that screen.


## PREPPING MATERIALS

make sure you are logged in to the VRChat SDK with the builder window visible - there's usually a red warning about the textures. as soon as it shows up make sure to hit `Auto Fix` or it's gonna make you redo all this hard work later. they may come back as you add and change materials, just hit auto fix again whenever it comes up.

- in the **project** view's materials folder there should be many orbs with familiar names. pick one and look at the **inspector**.
  - `unlock shader` if it is locked.
  - change shader from standard to `.poiyomi > poiyomi toon` open the dropdown.
    - `Color & Normals > Texture` has a blank box. from the **project** view's textures folder, drag the correct texture on to that.
    - go to `Rendering > Culling and Depth > Cull` and set it to `off` so backfaces are visible, if needed.
    - at the bottom of the shader options, find `VRChat Fallback Shader` change it to `standard > opaque > doublesided`
    - if the texture requires transparency, find the `Alpha Options` dropdown menu in `Color & Normals` and uncheck `force opaque`.
  - `lock in optimized shader`

repeat these steps for every material except your dead/ghost one, if you made one of those. you can right click on a material to `copy material` and then go to another one and `paste material properties` to make it faster, but you'll still need to swap in the appropriate textures for each one.

for now the main body won't be connected to all the outfit materials, we will add toggles for that soon.

## GHOSTLY material for when you're dead

I made a slightly more complicated shader for the dead outfit. it doesn't do a lot of what i want so i encourage everyone to mess around... maybe we can figure out some effects... we're restricted by the need for backfaces to be visible with these avatars.

here's a rundown of what i did. since vi only had one hairstyle i also had to make a new material for the dead version of the hair by copying/pasting/renaming it.

for any ghost textures that require transparency (usually hair) you'll need to make an emission mask texture out of them. we'll have to switch over to an image editing program for a bit. [paint.net](https://paint.net/download.html) is free so i'll go over using that. (thank murog for reminding me not everyone knows their way around art programs!)

 - in paint.net open your texture.tga
 - `adjustments > hue/saturation... ` turn lightness all the way up.
 - `ctrl+shift+n` to make a new layer. drag that new layer to underneath your texture.
 - use the bucket tool (shortcut `f`) to fill the new layer in with black.
 - save your texture as a png or jpeg or another tga (it will prompt you to flatten the image. this is fine.) make sure it is named something like texturename_emission.tga or whatever so you know what it's for.

once that's done make sure to drag those new files into your unity project's textures folder!

now, back to the unity material mines. for each ghostly material:
- poiyomi toon
- top right setting change from opaque to transclipping or transparent (whichever looks better to you)
- `Color & normals > Color and alpha` use the RGBA sliders to pick a tone to overlay onto your avatar. the A (alpha) value at the bottom will also change your avi's transparency *once you do the next step*; (also, you can save this swatch by clicking the little square in the swatches area at the bottom of the popup)
- `alpha options > uncheck force opaque` (now is transparent. you can go back and tweak the alpha value in color and alpha if you want)
- `Special FX > emissions >` check & open `emission 1` (0 doesnt do anything)
	- if material needs it (hair etc), drag the emmission mask texture you made into the emission mask slot.
	- `Emission Color` pick a color for your emissions. you can reuse the swatch from earlier or mix a new shade to your liking.
	- `Emission strength` 5
	- check `use base colours` ON
- `rendering > cull` off, `ZClip` on
- `fallback: standard > transparent > doublesided`

i also got some good results by turning on `Shading > Rim Lighting` and fussing with the bars in `color & blending` and `shape controls`. (no solid answers here just turn stuff up and down and see if it looks cool. try not to turn brightness up too high, unity won't show how it comes out in vr and you can really make it blinding.)

right click on the shader and copy material properties. paste this onto all your dead materials (you'll have to replace the textures each time!
it took a little fiddling to get the hair to behave. I found copying the material properties of the normal hair and pasting it on the ghost hair and then changing it back to transparent worked.)


## AVATAR DESCRIPTOR

this is the absolute base important thing you need for your avatar to work in VRChat.

- select your FBX in the  **hierarchy** and look at **inspector**.

- click `Add Component` and search for `VRC Avatar Descriptor`:
	- `view > edit view position` you'll see a little floating sphere with a gimbal to move around in the scene. align this vertically with the eyeline of your avatar, and align the depth with approximately the eyesockets. keep it centered on the X axis (between the eyes).
	- `Lipsync > Auto Detect` check that all your visemes got copied correctly and assign any missing ones. if you used the jaw flap method, you can set it to that instead, and then set the min and max jaw movement.
	- if you rigged the eyes, open `eye look > eyes`
		- in `transforms`, assign `left eye bone` and `right eye bone` to the correct bones from your armature
	  - in `rotation states` you can fuss with the limits on the eye movements so they point in the right directions and behave normally. i can't give you hard numbers here, just move those parameters around until each one looks good to you. don't forget that the left and right directions refer to the avatar's left and right, not yours.
	- if you made a blendshape for blinking, open the `eyelids` dropdown:  
		- `eyelid type`: blendshapes
		- `eyelids mesh`: drag in the body mesh from the hierarchy  
		- under `blendshape states` set `blink` to body mesh and `looking up`/`looking down` to `none`

TECHNICALLY you can call this done & upload it! it's playable now but it'll be wearing every outfit at once. let's keep adding stuff >:D



## OUTFIT SWAP TOGGLES

- select avatar in  **hierarchy** (you should see a blue selection outline) and look at the **inspector**.
- hit `Add Component` and search `Toggle (VRCFury)`
	- in *menu path* field, type `outfits/fishingoutfit` or whatever you want to call it. the `outfits/` part makes a subfolder on your radial menu, and you can tell other items to follow this same file path.
	- `Add Action > Object Toggle` (we are showing/hiding outfit parts)
	  -`Turn On:` drag in the outfit from the  **hierarchy** (this is your shoulderpads/helmet/skirt/tabbard/cape/whatever. now that it is set to ON that means its OFF everywhere else but here.)
	- Add Action `+` (this is now a tiny plus rather than a big button) `> Material Swap` (we are changing the texture on the body)
	  - set `Renderer` to your base body object. (you can drag it in from the  **hierarchy**)
	  - set `slot` to the base body texture slot (nude/underwear/whatever you called it)
	  - set `material` to the outfit material you want to change it to. (you can drag it in from the materials folder in the **project** view)
	- IF you made any blendshapes to go with this outfit (like hat hair) Add action `+ > Blendshape` and select the correct blendshape.
	- `options > saved between worlds`
	- `options > Enable Exclusive Tags` (this will make it so toggling an outfit on automatically turns the others off)
	  - in *Exclusive tag* field, type "outfit" or something. they should all have the same tag for this to work.


now we repeat all that for the remaining outfits:
- `right click` on your prev toggle, hit `Copy Component`.
- `right click` in the same space `> Paste Component As New`
- make a *menu path* name (outfits/partyoutfit)
- change `object toggle` to new outfit
- change material swap's `material` to new outfit material
- add or remove any blendshapes that need adding or removing
(leave `renderer` and `slot` as is)

if you want your underwear as an outfit:
- paste another of the same VRCFury toggle
- make a *menu path* name (outfits/undies)
- delete any actions. the rest of the outfits turn on the clothing so now they are automatically OFF for this one, and the material is already correct.
- `options > This Is Exclusive Off State`

if you don't want the underwear as an outfit, choose one of the other outfit toggles and set that one to `Default On` AND `This Is Exclusive Off State`

you can test all these toggles by adding `tools > gesture manager` and entering play mode from gesture manager. It's a good idea to check your work as you go.


## OPTIONAL PREFABS

adding premade prefabs like this isn't too hard, they usually come with tutorials. most of the time you just find the right prefab and drag it on to the character in the hierarchy. you can do it i believe in you

- [gogoloco](https://gogoloco.net/) lets you do a lot of nice sitting/lying poses in and out of VR and also adjust your position in space (flying!) it's FREE!
(it's honestly a little easier to download it from gumroad than to install it with VCC but you can do it that way too.)
- [syncdance](https://kiny.booth.pm/items/4881102) to do silly dances. costs money.

check out places like Booth, Jinxxy, Nexxy, gumroad etc. if you want to find more things to put on your avi.


## OPTIONAL PHYSBONES

[this tutorial](https://www.youtube.com/watch?v=PTTnWUkswkU) goes over it all except a couple of new things you can add (squash and stretch). if you made any physbones earlier in blender and have been wondering when they come into play, now is their time to shine.

if the scalings of the `collision radius` seem really, really weird (like they're gigantic unless you bring them down to .00001 size) then you didn't export the fbx with the right scaling settings (fbx all) and you're gonna have to start over in unity from the top or give up on physbones. don't ask me why i know this.

`gesture manager` is exceptionally useful for testing these!

## OPTIONAL PROPS

now those weapons or whatever handheld items you may have exported earlier will come into play.
[this tutorial](https://www.youtube.com/watch?v=m3SH2_7Erqo&t=53s) puts it clearly and concisely!

essentially you're using vrcfury's `armature link` to attach the item to the bone of your choice on the avatar (in our case probably left or right hand). it's easy to use this method for all sorts of props that you want to stick to any part of your body.

optionally, just like the outfits: make the vrcfury toggle menu path something like `weapons/itemname` (so they are all in the same weapons folder) and give them exclusive tags like `lefthand` and `righthand` (so that they automatically replace each other and you arent holding too many things at once).


## UPLOADING AVATAR

open `VRChat SDK > Control Panel` if it isn't still open. you should have already logged in earlier. go to the *builder* tab and make sure the right avatar is selected. name it! write a desc! capture a pic from the scene!

as long as the warning panel is only yellows, no red, then you're good to upload your avatar!


thanks for reading all this!! i hope it isn't too difficult. feel free to message me if you need help at any point in the process! i'd be so happy to help prep anything! especially the blender stuff. armatures are fun to me :D







### SOMEDAY WE'LL FIGURE OUT

- a better ghostly material
- maybe somehow exporting and applying animations... that's some big brained stuff...
