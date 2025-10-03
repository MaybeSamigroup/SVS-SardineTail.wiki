# Really Quick Guide

## Exam1: Adding eye gradation texture

1. Enable the development package loading option in the plugin settings.

   <img width="641" height="146" alt="PluginSetting" src="https://github.com/user-attachments/assets/23a9c1c7-d58e-448c-a288-35566044fb23" />

2. Quit your game and take a picture of your supper or snack.

   <img width="740" height="755" alt="MySnack" src="https://github.com/user-attachments/assets/2b127b02-75c2-4997-bcb7-e262f168cbf0" />

3. Create your first development package as follows.

   <img width="471" height="965" alt="DevelopmentPackage" src="https://github.com/user-attachments/assets/042efa85-0876-4b54-9e1b-4176348cd30f" />

4. Create your first `mt_eye_gradation` category mod named `MyMod`, and place a grayscale PNG version of your supper or snack picture as `ColorMaskTex.png`.

   <img width="432" height="141" alt="MyMod" src="https://github.com/user-attachments/assets/7513d9ce-47f8-4dae-add6-a32e761cad8a" />

5. Start your game and examine the result. You'll see your mod in the options, and your supper or snack in her eyes.

   <img width="960" height="799" alt="Examine" src="https://github.com/user-attachments/assets/c129c9bb-3548-4adf-9cad-beda3cdde2d3" />

6. Once you're satisfied with your modding, add a thumbnail texture to the mod.

   <img width="581" height="144" alt="Add thumbnail" src="https://github.com/user-attachments/assets/a9c3b888-1e99-4ffa-ac3f-44e6569fca73" />

7. Drag and drop the development package onto StpBuilder. The stp package for distribution will appear next to your development package.

   <img width="429" height="272" alt="Packaging" src="https://github.com/user-attachments/assets/ee8188ed-1b5c-4cd9-a2c1-e827e2c58326" />

8. Share it with others and have fun!

   <img width="973" height="825" alt="ShareItWithOthers" src="https://github.com/user-attachments/assets/7372a472-afb7-41c6-ae66-bc671932d4de" />

Note.

* Simple texture mods are loadable both Aicomi and SamabakeScramble, but may appear different due to shader differences.

* First of all, you have to know the category of option in Character Creation which you want to modify.

* For correspondence between categories and options, refer the [Category directory and predefined defaults](https://github.com/MaybeSamigroup/SVS-SardineTail/wiki#category-directory-and-predefined-defaults) in the package specification.

* Most categories starting with `mt_` can be modified in a similar way, but alternative texture name (eg., `ColorMaskTex.png` in the example above) varies by category.

## Exam2: Shortening garter belt

Let's consider about shortening this bit long garter.

<img width="1100" height="320" alt="ItIsTooLong" src="https://github.com/user-attachments/assets/331b0254-c1f2-47af-951f-f6d6d4baad30" />

Prerequisites.

* You needs [Sb3UGS](https://github.com/enimaroah-cubic/Sb3UGS) to specify vanilla assets to reference.

1. Identify the underlying assets from item definition list contained in these `AssetBundles`.
   * Use `Sb3UGS` to inspect their contents.

   <img width="1146" height="475" alt="LookForUnderlyingItem" src="https://github.com/user-attachments/assets/db4933f3-a7fe-44d8-ac99-028bb5c0a151" />

2. Item definition lists are named after their category.
   Specify the list by the category you want to modify.
   Within the list, specify the item by its `Name` field.

   <img width="1952" height="767" alt="ThatIsIt" src="https://github.com/user-attachments/assets/750280db-1ac2-4ca4-90d1-479f0431aaf4" />

3. Once you specify the item definition, create a mod folder as in Exam1 and add new `values.json` file.

   <img width="940" height="257" alt="CreateModFolderAndValues" src="https://github.com/user-attachments/assets/43e9b0df-2817-4a88-a914-3defe1a8c9ac" />

4. Open `values.json` and copy only the definitions that differ from the defaults described in the [spec](https://github.com/MaybeSamigroup/SVS-SardineTail/wiki#category-directory-and-predefined-defaults).
   * Be aware typo in field names. I made often.

   <img width="832" height="453" alt="DefineValuesDifferentFromDefaults" src="https://github.com/user-attachments/assets/7ed1c2fe-3389-402f-bc34-77aa3b28a005" />

5. For this example, you need to mod `MainTex`. Start the game and acquire modification base using `SardineHead`.

   <img width="1163" height="1061" alt="PickupOriginalTextureToModify" src="https://github.com/user-attachments/assets/f19ae44e-cf72-4d5d-bd12-1092223ccdb7" />

6. Place the exported texture into the mod folder and rename it to `MainTex.png`.
7. Adjust `values.json` accordingly:
   * Remove `MainTexAB` field to default to `sardinetail.unity3d` as defined in the [spec](https://github.com/MaybeSamigroup/SVS-SardineTail/wiki#category-directory-and-predefined-defaults).
   * Remove `MainTex` field to reference `MainTex.png` in the mod folder, which SardineTail will forge as an asset within `sardinetail.unity3d`.

   <img width="1031" height="207" alt="RenameAndPlaceInModFolder" src="https://github.com/user-attachments/assets/d724353e-665e-4c6c-88a7-f8d66e77a5ed" />
   
8. Restart the game and preview your mod.
   Edit `MainTex.png` with an external tool, reselect your mod to update the preview. Repeat until satisfied.

   <img width="640" height="403" alt="PreviewYourModAndEditTextureInExternalTools" src="https://github.com/user-attachments/assets/ef7eff0d-439a-413d-b247-6bc05f38875c" />

9. Remaining process are same as Exam1:
   Add thumbnail, build stp from development package and distribute. Have fun modding!

   <img width="640" height="513" alt="ItIsTooShortThisTimeButYouSatisfied,OK?" src="https://github.com/user-attachments/assets/1fa86a82-bbf2-4a58-9682-3d0b2ea509f0" />
