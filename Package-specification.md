# Package specification

SardineTail supports two form of package, Release and Development.

Release package is extension modified zip archive and searched from every subdirectories of

`sardines`

in GameRoot.

Development package is directories under 

`UserData/plugin/SamabakeScramble.SardineTail/packages`

and works as if packaged in zip archive.

Development package is only enabled by configuration.

## Naming convention of package

`packageId` part is identity of package, then if you change it, save file made in previous versions may lost compatibility.

`version` part is parsed as System.Version in .net6. So see also it for detail.

https://learn.microsoft.com/en-us/dotnet/fundamentals/runtime-libraries/system-version

If there are multiple version of a package found, only latest one is loaded.

If there are multiple, same latest version of a package like these;

* sardines/sample-1.0.0.stp
* sardines/subdir/sample-1.0.0.stp
* UserData/plugin/SamabakeScramble.SardineTail/packages/sample-1.0.0

one of but unpredictable will be loaded.

### Release (zip archived) package

```abnf
packageName = packageId "-" version ".stp"
packageId = 1*(fchar)
varsion = 1*(DIGIT) 1*3vpart
vpart = "." 1*(DIGIT)
fchar = any character possible in directory/file on os.
```

example: sample-1.0.0.stp

### Development package

```abnf
packageName = packageId "-" version
packageId = 1*(fchar)
varsion = 1*(DIGIT) 1*3vpart
vpart = "." 1*(DIGIT)
fchar = any character possible in directory/file on os.
```

example: sample-1.0.0

## Structure of package

Unlike hard mod or beloved Sideloader's zipmod,

SardineTail **does not require list(csv) file**, most of those values are provided as predefined defaults.

And remaining values should be represented by directory, files names and optional json file. 

A valid SardinTail's Packages (.stp) must contain at least one of `category directories`.

Each directory name represents `ChaListDefine.CategoryNo`, aka first line of \*.csv in Sideloader's zipmod (\*).

(* And distribution number in second line is automatically set to 0 in SardineTail) 

SardineTail is look in to sub directories of each categorry directory until all required (default value is not predefined) keys are assined.

## Value representation

Each value representation is different from it's `Type` in [Category definition](#Category-directory-and-predefined-defaults) section.

### Name

Name type (which is used in game display) is assigned from last directory name when all requirements met.

For example, an minimal mt_face_detail category mod will be following structure.

![image](https://github.com/user-attachments/assets/c8db4771-78fd-4e64-8e20-740217cb1d5b)

Name and LineMask is required key for mt_face_detail,

so LineMask.png is assigned as LineMask value and as the last required key,

Name is `Your mod name`; took from the directory name 

### Text

Text type is assigned via `values.json` in directory and it's simple key:value json.

values assigned in intermediate directory are shared in sub directory, so for example following structure is valid.

* example-package-0.0.2.stp
  * co_top
    * males
      * values.json(*1)
      * mods for male1
      * mods for male2
      * mods for male3
    * females
      * values.json(*2)
      * mods for female1
      * mods for female2
      * mods for female3

Content of *1:
```json
{ "Sex": "2" }
```

Content of *2: (it's default, you never need this in fact)
```json
{ "Sex": "3" }
```

### Image

If there are `Key`.png in directory, it will assigned to correspond Image type Key.

You can also assign a asset in packaged asset bundle (.unity3d) via `values.json`.

Reference to asset must be following format:

(Your unity3d file path from the package root):(Your asset name)

for example:

```json
{ "MainTex": "bundles/yourbundle.unity3d:yourasset" }
```

And also, you can reference a packaged .png file via `values.json`.

Reference to .png file must be following format:

(Your .png file)/(path from the)/(package root)

for example, if you want to share same thumbnail for a `set coordinate`, can be represented by below.

* package-0.0.3.stp
  * co_top
    * my set coordinate top
      * values.json (*1)
      * MainTex.png
      * ColorMaskTex.png
      * ThumbTex.png
  * co_bot
    * my set coordinate bot
      * MainTex.png
      * ColorMaskTex.png
      * values.json (*2)

Content of *1:
```json
{   "MainData": "bundles/yourbundle.unity3d:top" }
```
Content of *2:
```json
{
  "MainData": "bundles/yourbundle.unity3d:bot",
  "ThumbTex:": "co_top/my set coordinate top/ThumbTex.png"
}
```

### Asset

Asset type is assigned via `values.json`.

Reference format is same to Image type.

for example:

```json
{ "MainData": "bundles/yourbundle.unity3d:yourasset" }
```

## Category directory and predefined defaults

### bodypaint_layout

| Key | Kind | Name | PosX | PosY | Rot | Scale | CenterX | MoveX | CenterY | MoveY | CenterScale | AddScale | ThumbAB | ThumbTex |
| - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Name | Text | Text | Text | Text | Text | Text | Text | Text | Text | Text | Text | Image |
| Default | 0 |  |  |  | 0 | -4 | 0 | 0 | 0 | 0 | -4 | 4.5 | sardinetail.unity3d | thumb_na |

### facepaint_layout

| Key | Kind | Name | PosX | PosY | Rot | Scale | CenterX | MoveX | CenterY | MoveY | CenterScale | AddScale | ThumbAB | ThumbTex |
| - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Name | Text | Text | Text | Text | Text | Text | Text | Text | Text | Text | Text | Image |
| Default | 0 |  |  |  | 0 | -2.5 | 0 | 0 | 0 | 0 | -2.5 | 3 | sardinetail.unity3d | thumb_na |

### mole_layout

| Key | Kind | Name | PosX | PosY | Rot | Scale | CenterX | MoveX | CenterY | MoveY | CenterScale | AddScale | ThumbAB | ThumbTex |
| - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Name | Text | Text | Text | Text | Text | Text | Text | Text | Text | Text | Text | Image |
| Default | 0 |  |  |  | 0 | -0.8 | 0 | 0 | 0 | 0 | -0.8 | 1 | sardinetail.unity3d | thumb_na |

### bo_body

| Key | Kind | Possess | Name | MainManifest | MainAB | MainData | ShapeAnimeAB | ShapeAnime | MainTexAB | MainTex |
| - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Text | Name | Text | Text | Asset | Text | Asset| Text | Image |
| Default | 0 | 1 |  | abdata | sardinetail.unity3d |  | sardinetail.unity3d |  | sardinetail.unity3d |  |

### bo_head

| Key | Kind | Possess | Name | MainManifest | MainAB | MainData | ShapeAnimeAB | ShapeAnime | MainTexAB | MainTex | ColorMaskAB | ColorMaskTex | ThumbAB | ThumbTex | Preset |
| - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Text | Name | Text | Text | Asset | Text | Asset| Text | Image | Text | Image | Text | Image | Text |
| Default | 0 | 1 |  | abdata | sardinetail.unity3d |  | sardinetail.unity3d |  | sardinetail.unity3d |  | sardinetail.unity3d |  | sardinetail.unity3d | thumb_na |  |

### bo_hair_b

| Key | Kind | Possess | Name | MainManifest | MainAB | MainData | SetHair | ThumbAB | ThumbTex | Image | Attribute | Detail |
| - | - | - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Text | Name | Text | Text | Asset | Text | Text | Image | Text | Text | Text |
| Default | 1 | 1 |  | abdata | sardinetail.unity3d |  | 0 | sardinetail.unity3d | thumb_na | 0/1/2/3/4/5 | 0/1 | 0/4 |

### bo_hair_f

| Key | Kind | Possess | Name | MainManifest | MainAB | MainData | ThumbAB | ThumbTex | Image | Attribute | Detail |
| - | - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Text | Name | Text | Text | Asset | Text | Image | Text | Text | Text |
| Default | 0 | 1 |  | abdata | sardinetail.unity3d |  | sardinetail.unity3d | thumb_na | 0/1/2/3/4/5 | 0/1/2/3/4/5 | 0/1/2/3/4/5 |

### bo_hair_s

| Key | Kind | Possess | Name | MainManifest | MainAB | MainData | ThumbAB | ThumbTex | Image | Attribute | Detail |
| - | - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Text | Name | Text | Text | Asset | Text | Image | Text | Text | Text |
| Default | 0 | 1 |  | abdata | sardinetail.unity3d |  | sardinetail.unity3d | thumb_na | 0/1/2/3/4/5 | 0/1/2/3/4/5 | 0/3/4/5 |

### bo_hair_o

| Key | Kind | Possess | Name | MainManifest | MainAB | MainData | ThumbAB | ThumbTex | Image | Attribute | Detail |
| - | - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Text | Name | Text | Text | Asset | Text | Image | Text | Text | Text |
| Default | 0 | 1 |  | abdata | sardinetail.unity3d |  | sardinetail.unity3d | thumb_na | 0/1/2/3/4/5 | 0/1/2/3/4/5 | 0/1/2/3/4/5 |

### co_top

| Key | Kind | Possess | Name | MainManifest | MainAB | MainData | NormalData | StateType | NotBra | NoShake | Sex | OverTopMaskAB | OverTopMask | OverBotMaskAB | OverBotMask | MainTexAB | MainTex | ColorMaskAB | ColorMaskTex | MainTex02AB | MainTex02 | ColorMask02AB | ColorMask02Tex | MainTex03AB | MainTex03 | ColorMask03AB | ColorMask03Tex | PaintMaskAB | PaintMask | NipHide | KokanHide | HalfUndress | ThumbAB | ThumbTex | Image | Attribute | Detail | Sort |
| - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Text | Name | Text | Text | Asset | Text | Text | Text | Text | Text | Text | Image | Text | Image | Text | Image | Text | Image | Text | Image | Text | Image | Text | Image | Text | Image | Text | Image | Text | Text | Text | Text | Image | Text | Text | Text | Text |
| Default | 4 | 1 |  | abdata | sardinetail.unity3d |  | 0 | 0 | 0 | 0 | 3 | sardinetail.unity3d | 0 | sardinetail.unity3d | 0 | sardinetail.unity3d |  | sardinetail.unity3d |  | sardinetail.unity3d | 0 | sardinetail.unity3d | 0 | sardinetail.unity3d | 0 | sardinetail.unity3d | 0 | sardinetail.unity3d | 0 | 1 | 0 | 0 | sardinetail.unity3d | thumb_na | 0/1/2/3/4/5 | 0/1/3 | 0/1/3 | 5 |

### co_bot

| Key | Kind | Possess | Name | MainManifest | MainAB | MainData | StateType | Coordinate | HideShorts | NoShake | SkirtType | Sex | OverTopMaskAB | OverTopMask | OverBotMaskAB | OverBotMask | MainTexAB | MainTex | ColorMaskAB | ColorMaskTex | MainTex02AB | MainTex02 | ColorMask02AB | ColorMask02Tex | MainTex03AB | MainTex03 | ColorMask03AB | ColorMask03Tex | PaintMaskAB | PaintMask | KokanHide | ThumbAB | ThumbTex | Image | Attribute | Detail |
| - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Text | Name | Text | Text | Asset | Text | Text | Text | Text | Text | Text | Text | Image | Text | Image | Text | Image | Text | Image | Text | Image | Text | Image | Text | Image | Text | Image | Text | Image | Text | Text | Image | Text | Text | Text |
| Default | 4 | 1 |  | abdata | sardinetail.unity3d |  | 1 | 0 | 1 | 0 | 0 | 3 | sardinetail.unity3d | 0 | sardinetail.unity3d | 0 | sardinetail.unity3d |  | sardinetail.unity3d |  | sardinetail.unity3d | 0 | sardinetail.unity3d | 0 | sardinetail.unity3d | 0 | sardinetail.unity3d | 0 | sardinetail.unity3d | 0 | 0 | sardinetail.unity3d | thumb_na | 0/1/2 | 0/3 | 0/1/2/3 |

### co_bra

| Key | Kind | Possess | Name | MainManifest | MainAB | MainData | NormalData | StateType | Coordinate | MabUV | Sex | OverTopMaskAB | OverTopMask | OverBotMaskAB | OverBotMask | MainTexAB | MainTex | ColorMaskAB | ColorMaskTex | MainTex02AB | MainTex02 | ColorMask02AB | ColorMask02Tex | PaintMaskAB | PaintMask | NipHide | KokanHide | HalfUndress | ThumbAB | ThumbTex | Image | Attribute | Detail | Sort |
| - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Text | Name | Text | Text | Asset | Text | Text | Text | Text | Text | Text | Image | Text | Image | Text | Image | Text | Image | Text | Image | Text | Image | Text | Image | Text | Text | Text | Text | Image | Text | Text | Text | Text |
| Default | 1 | 1 |  | abdata | sardinetail.unity3d |  | 0 | 1 | 0 | 0 | 3 | sardinetail.unity3d | 0 | sardinetail.unity3d | 0 | sardinetail.unity3d |  | sardinetail.unity3d |  | sardinetail.unity3d | 0 | sardinetail.unity3d | 0 | sardinetail.unity3d | 0 | 1 | 0 | 0 | sardinetail.unity3d | thumb_na | 0/1/2/3/4/5 | 0/3 | 0/1/2/3 | 0 |

### co_shorts

| Key | Kind | Possess | Name | MainManifest | MainAB | MainData | StateType | Sex | OverTopMaskAB | OverTopMask | OverBotMaskAB | OverBotMask | MainTexAB | MainTex | ColorMaskAB | ColorMaskTex | MainTex02AB | MainTex02 | ColorMask02AB | ColorMask02Tex | PaintMaskAB | PaintMask | KokanHide | ThumbAB | ThumbTex | Image | Attribute | Detail | Sort |
| - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Text | Name | Text | Text | Asset | Text | Text | Text | Image | Text | Image | Text | Image | Text | Image | Text | Image | Text | Image | Text | Image | Text | Text | Image | Text | Text | Text | Text |
| Default | 1 | 1 |  | abdata | sardinetail.unity3d |  | 0 | 3 | sardinetail.unity3d | 0 | sardinetail.unity3d | 0 | sardinetail.unity3d |  | sardinetail.unity3d |  | sardinetail.unity3d | 0 | sardinetail.unity3d | 0 | sardinetail.unity3d | 0 | 1 | sardinetail.unity3d | thumb_na | 0/1/2/3/4/5 | 0/1/3 | 0/1/2/3/4 | 5 |

### co_gloves

| Key | Kind | Possess | Name | MainManifest | MainAB | MainData | StateType | NailHide | Sex | MainTexAB | MainTex | ColorMaskAB | ColorMaskTex | MainTex02AB | MainTex02 | ColorMask02AB | ColorMask02Tex | PaintMaskAB | PaintMask | ThumbAB | ThumbTex | Image | Attribute | Detail |
| - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Text | Name | Text | Text | Asset | Text | Text | Text | Text | Image | Text | Image | Text | Image | Text | Image | Text | Image | Text | Image | Text | Text | Text |
| Default | 0 | 1 |  | abdata | sardinetail.unity3d |  | 1 | 1 | 3 | sardinetail.unity3d |  | sardinetail.unity3d |  | sardinetail.unity3d | 0 | sardinetail.unity3d | 0 | sardinetail.unity3d | 0 | sardinetail.unity3d | thumb_na | 0/1/2/3/4/5 | 0 | 0 |

### co_panst

| Key | Kind | Possess | Name | MainManifest | MainAB | MainData | StateType | Sex | MainTexAB | MainTex | ColorMaskAB | ColorMaskTex | MainTex02AB | MainTex02 | ColorMask02AB | ColorMask02Tex | PaintMaskAB | PaintMask | KokanHide | ThumbAB | ThumbTex | Image | Attribute | Detail |
| - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Text | Name | Text | Text | Asset | Text | Text | Text | Image | Text | Image | Text | Image | Text | Image | Text | Image | Text | Text | Image | Text | Text | Text |
| Default | 0 | 1 |  | abdata005_00 | sardinetail.unity3d |  | 1 | 3 | sardinetail.unity3d |  | sardinetail.unity3d |  | sardinetail.unity3d | 0 | sardinetail.unity3d | 0 | sardinetail.unity3d | 0 | 0 | sardinetail.unity3d | thumb_na | 99 | 99 | 0/1/2/3 |

### co_socks

| Key | Kind | Possess | Name | MainManifest | MainAB | MainData | StateType | SocksDent | Sex | MainTexAB | MainTex | ColorMaskAB | ColorMaskTex | MainTex02AB | MainTex02 | ColorMask02AB | ColorMask02Tex | DentTexAB | DentTex | PaintMaskAB | PaintMask | ThumbAB | ThumbTex | Image | Attribute | Detail |
| - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Text | Name | Text | Text | Asset | Text | Text | Text | Text | Image | Text | Image | Text | Image | Text | Image | Text | Image | Text | Image | Text | Image | Text | Text | Text |
| Default | 1 | 1 |  | abdata | sardinetail.unity3d |  | 1 | 0 | 3 | sardinetail.unity3d |  | sardinetail.unity3d |  | sardinetail.unity3d | 0 | sardinetail.unity3d | 0 | sardinetail.unity3d | 0 | sardinetail.unity3d | 0 | sardinetail.unity3d | thumb_na | 0/1/2/3/4/5 | 0/1/5/6 | 0/1/2/3 |

### co_shoes

| Key | Kind | Possess | Name | MainManifest | MainAB | MainData | StateType | ShoesType | Sex | MainTexAB | MainTex | ColorMaskAB | ColorMaskTex | MainTex02AB | MainTex02 | ColorMask02AB | ColorMask02Tex | PaintMaskAB | PaintMask | ThumbAB | ThumbTex | Image | Attribute | Detail |
| - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Text | Name | Text | Text | Asset | Text | Text | Text | Text | Image | Text | Image | Text | Image | Text | Image | Text | Image | Text | Image | Text | Text | Text |
| Default | 1 | 1 |  | abdata | sardinetail.unity3d |  | 1 | 1 | 1 | sardinetail.unity3d |  | sardinetail.unity3d |  | sardinetail.unity3d | 0 | sardinetail.unity3d | 0 | sardinetail.unity3d | 0 | sardinetail.unity3d | thumb_na | 0/1/2/3/4 | 0 | 0/1/2/3 |

### ao_hair

| Key | Kind | Possess | Name | MainManifest | MainAB | MainData | Parent | ThumbAB | ThumbTex | Image | Attribute | Detail | Sort |
| - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Text | Name | Text | Text | Asset | Text | Text | Image | Text | Text | Text | Text |
| Default | 0 | 1 |  | abdata | sardinetail.unity3d |  | a_n_hair_pin | sardinetail.unity3d | thumb_na | 0/1/2/3/4 | 0/1/2/3/4/5/6/7/11 | 0 | 0 |

### ao_head

| Key | Kind | Possess | Name | MainManifest | MainAB | MainData | Parent | HideHair | ThumbAB | ThumbTex | Image | Attribute | Detail | Sort |
| - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Text | Name | Text | Text | Asset | Text | Text | Text | Image | Text | Text | Text | Text |
| Default | 0 | 1 |  | abdata | sardinetail.unity3d |  | a_n_hair_twin_L | 0 | sardinetail.unity3d | thumb_na | 0/1/2/4 | 0 | 0 | 0 |

### ao_face

| Key | Kind | Possess | Name | MainManifest | MainAB | MainData | Parent | ThumbAB | ThumbTex | Image | Attribute | Detail | Sort |
| - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Text | Name | Text | Text | Asset | Text | Text | Image | Text | Text | Text | Text |
| Default | 0 | 1 |  | abdata | sardinetail.unity3d |  | a_n_megane | sardinetail.unity3d | thumb_na | 0/1/2/3/4/5 | 0/1/2/3/4/5/6/7/11 | 0 | 0 |

### ao_neck

| Key | Kind | Possess | Name | MainManifest | MainAB | MainData | Parent | ThumbAB | ThumbTex | Image | Attribute | Detail | Sort |
| - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Text | Name | Text | Text | Asset | Text | Text | Image | Text | Text | Text | Text |
| Default | 0 | 1 |  | abdata | sardinetail.unity3d |  | a_n_bust | sardinetail.unity3d | thumb_na | 0/1/2/3/4 | 0/1/2/3/4/5/6/7/9/11 | 0 | 0 |

### ao_body

| Key | Kind | Possess | Name | MainManifest | MainAB | MainData | Parent | ThumbAB | ThumbTex | Image | Attribute | Detail | Sort |
| - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Text | Name | Text | Text | Asset | Text | Text | Image | Text | Text | Text | Text |
| Default | 0 | 1 |  | abdata | sardinetail.unity3d |  | a_n_back | sardinetail.unity3d | thumb_na | 0/1/2/3/4/5 | 0/1/2/3/5/6/7 | 1 | 0 |

### ao_waist

| Key | Kind | Possess | Name | MainManifest | MainAB | MainData | Parent | ThumbAB | ThumbTex | Image | Attribute | Detail | Sort |
| - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Text | Name | Text | Text | Asset | Text | Text | Image | Text | Text | Text | Text |
| Default | 0 | 1 |  | abdata | sardinetail.unity3d |  | a_n_waist_b | sardinetail.unity3d | thumb_na | 0/1/2/3/4/5 | 99 | 0 | 0 |

### ao_leg

| Key | Kind | Possess | Name | MainManifest | MainAB | MainData | Parent | ThumbAB | ThumbTex | Image | Attribute | Detail | Sort |
| - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Text | Name | Text | Text | Asset | Text | Text | Image | Text | Text | Text | Text |
| Default | 0 | 1 |  | abdata | sardinetail.unity3d |  | a_n_leg_L | sardinetail.unity3d | thumb_na | 0/1/2/3/4/5 | 0/4/11 | 0 | 0 |

### ao_arm

| Key | Kind | Possess | Name | MainManifest | MainAB | MainData | Parent | ThumbAB | ThumbTex | Image | Attribute | Detail | Sort |
| - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Text | Name | Text | Text | Asset | Text | Text | Image | Text | Text | Text | Text |
| Default | 0 | 1 |  | abdata | sardinetail.unity3d |  | a_n_wrist_L | sardinetail.unity3d | thumb_na | 0/1/2/3/4/5 | 0/1/2/3/4/5/6 | 0 | 0 |

### ao_hand

| Key | Kind | Possess | Name | MainManifest | MainAB | MainData | Parent | ThumbAB | ThumbTex | Image | Attribute | Detail | Sort |
| - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Text | Name | Text | Text | Asset | Text | Text | Image | Text | Text | Text | Text |
| Default | 0 | 1 |  | abdata | sardinetail.unity3d |  | a_n_ind_L | sardinetail.unity3d | thumb_na | 0/1/2/3/4/5 | 0/1/2/3/4/5/6/9/11 | 0 | 0 |

### ao_kokan

| Key | Kind | Possess | Name | MainManifest | MainAB | MainData | Parent | ThumbAB | ThumbTex | Image | Attribute | Detail | Sort |
| - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Text | Name | Text | Text | Asset | Text | Text | Image | Text | Text | Text | Text |
| Default | 0 | 1 |  | abdata_01 | sardinetail.unity3d |  | a_n_kokan | sardinetail.unity3d | thumb_na | 5 | 99 | 1 | 0 |

### mt_face_detail

| Key | Kind | Possess | Name | MainAB | NormallMapDetail | LineMask | ThumbAB | ThumbTex | Image | Attribute | Detail |
| - | - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Text | Name | Text | Image | Image | Text | Image | Text | Text | Text |
| Default | 0 | 1 |  | sardinetail.unity3d | 0 |  | sardinetail.unity3d | thumb_na | 99 | 99 | 99 |

### mt_eyeshadow

| Key | Kind | Possess | Name | MainAB | EyeshadowTex | ThumbAB | ThumbTex | Image | Attribute | Detail |
| - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Text | Name | Text | Image | Text | Image | Text | Text | Text |
| Default | 0 | 1 |  | sardinetail.unity3d |  | sardinetail.unity3d | thumb_na | 1/2/3/4/5 | 0/1/2 | 0 |

### mt_cheek

| Key | Kind | Possess | Name | MainAB | CheekTex | ThumbAB | ThumbTex | Image | Attribute | Detail |
| - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Text | Name | Text | Image | Text | Image | Text | Text | Text |
| Default | 0 | 1 |  | sardinetail.unity3d |  | sardinetail.unity3d | thumb_na | 1/2/3/4/5 | 0/1/2 | 0 |

### mt_lip

| Key | Kind | Possess | Name | MainAB | LipTex | ThumbAB | ThumbTex | Image | Attribute | Detail |
| - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Text | Name | Text | Image | Text | Image | Text | Text | Text |
| Default | 0 | 1 |  | sardinetail.unity3d |  | sardinetail.unity3d | thumb_na | 1/2/3/4/5 | 2/3 | 0 |

### mt_lipline

| Key | Kind | Possess | Name | MainAB | LiplineTex | ThumbAB | ThumbTex | Image | Attribute | Detail |
| - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Text | Name | Text | Image | Text | Image | Text | Text | Text |
| Default | 0 | 1 |  | sardinetail.unity3d |  | sardinetail.unity3d | thumb_na | 0/1/2/3/4/5 | 1/2/3/4 | 0 |

### mt_face_paint

| Key | Kind | Possess | Name | MainAB | PaintTex | ThumbAB | ThumbTex | Image | Attribute | Detail |
| - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Text | Name | Text | Image | Text | Image | Text | Text | Text |
| Default | 0 | 1 |  | sardinetail.unity3d |  | sardinetail.unity3d | thumb_na | 0/1/2/3/4/5 | 0 | 0 |

### mt_eyebrow

| Key | Kind | Possess | Name | MainAB | EyebrowTex | ThumbAB | ThumbTex | Image | Attribute | Detail |
| - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Text | Name | Text | Image | Text | Image | Text | Text | Text |
| Default | 0 | 1 |  | sardinetail.unity3d |  | sardinetail.unity3d | thumb_na | 0/1/2/3/4/5 | 0 | 0 |

### mt_eye_white

| Key | Kind | Possess | Name | MainAB | EyeWhiteTex | ThumbAB | ThumbTex | Image | Attribute | Detail |
| - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Text | Name | Text | Image | Text | Image | Text | Text | Text |
| Default | 0 | 1 |  | sardinetail.unity3d |  | sardinetail.unity3d | thumb_na | 0/1/2/3/4/5 | 0 | 0 |

### mt_eye

| Key | Kind | Possess | Name | MainAB | EyeTex | ThumbAB | ThumbTex | Image | Attribute | Detail |
| - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Text | Name | Text | Image | Text | Image | Text | Text | Text |
| Default | 0 | 1 |  | sardinetail.unity3d |  | sardinetail.unity3d | thumb_na | 0/1/2/3/4/5 | 0 | 0 |

### mt_eye_gradation

| Key | Kind | Possess | Name | MainAB | ColorMaskTex | ThumbAB | ThumbTex | Image | Attribute | Detail |
| - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Text | Name | Text | Image | Text | Image | Text | Text | Text |
| Default | 0 | 1 |  | sardinetail.unity3d |  | sardinetail.unity3d | thumb_na | 0/1/1/2/3/4/5 | 0 | 0 |

### mt_eye_hi_up

| Key | Kind | Possess | Name | MainAB | EyeHiUpTex | ThumbAB | ThumbTex | Image | Attribute | Detail |
| - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Text | Name | Text | Image | Text | Image | Text | Text | Text |
| Default | 0 | 1 |  | sardinetail.unity3d |  | sardinetail.unity3d | thumb_na | 0/1/2/3/4/5 | 0 | 0 |

### mt_eyeline_up

| Key | Kind | Possess | Name | MainAB | EyelineUpTex | EyelineShadowTex | ThumbAB | ThumbTex | Image | Attribute | Detail |
| - | - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Text | Name | Text | Image | Image | Text | Image | Text | Text | Text |
| Default | 0 | 1 |  | sardinetail.unity3d |  | 0 | sardinetail.unity3d | thumb_na | 0/1/2/3/4/5 | 0 | 0 |

### mt_eyeline_down

| Key | Kind | Possess | Name | MainAB | EyelineDownTex | ThumbAB | ThumbTex | Image | Attribute | Detail |
| - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Text | Name | Text | Image | Text | Image | Text | Text | Text |
| Default | 0 | 1 |  | sardinetail.unity3d |  | sardinetail.unity3d | thumb_na | 0/1/2/3/4/5 | 0 | 0 |

### mt_nose

| Key | Kind | Possess | Name | MainAB | NoseTex | ThumbAB | ThumbTex | Image | Attribute | Detail |
| - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Text | Name | Text | Image | Text | Image | Text | Text | Text |
| Default | 0 | 1 |  | sardinetail.unity3d |  | sardinetail.unity3d | thumb_na | 0/1/2/4/5 | 0 | 0 |

### mt_mole

| Key | Kind | Possess | Name | MainAB | MoleTex | ThumbAB | ThumbTex | MoleLayoutID | Image | Attribute | Detail |
| - | - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Text | Name | Text | Image | Text | Image | Text | Text | Text | Text |
| Default | 0 | 1 |  | sardinetail.unity3d |  | sardinetail.unity3d | thumb_na | 0 | 99 | 0 | 0 |

### mt_eyepipil

| Key | Kind | Possess | Name | MainAB | EyepipilTex | ThumbAB | ThumbTex | Image | Attribute | Detail |
| - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Text | Name | Text | Image | Text | Image | Text | Text | Text |
| Default | 0 | 1 |  | sardinetail.unity3d |  | sardinetail.unity3d | thumb_na | 0/1/2/3/4/5 | 0 | 0 |

### mt_eyelid

| Key | Kind | Possess | Name | MainAB | EyelidTex | ThumbAB | ThumbTex | Image | Attribute | Detail |
| - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Text | Name | Text | Image | Text | Image | Text | Text | Text |
| Default | 0 | 1 |  | sardinetail.unity3d |  | sardinetail.unity3d | thumb_na | 0/1/2/3/4/5 | 0 | 0 |

### mt_body_detail

| Key | Kind | Possess | Name | MainAB | NormallMapDetail | LineMask | Sex | ThumbAB | ThumbTex | Image | Attribute | Detail |
| - | - | - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Text | Name | Text | Image | Image | Text | Text | Image | Text | Text | Text |
| Default | 0 | 1 |  | sardinetail.unity3d |  |  | 3 | sardinetail.unity3d | thumb_na | 0/1/2/3/4/5 | 0 | 0 |

### mt_body_paint

| Key | Kind | Possess | Name | MainAB | PaintTex | ThumbAB | ThumbTex | Image | Attribute | Detail |
| - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Text | Name | Text | Image | Text | Image | Text | Text | Text |
| Default | 0 | 1 |  | sardinetail.unity3d |  | sardinetail.unity3d | thumb_na | 0/1/2/3/4/5 | 0 | 0 |

### mt_sunburn

| Key | Kind | Possess | Name | MainAB | SunburnTex | ThumbAB | ThumbTex | Image | Attribute | Detail |
| - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Text | Name | Text | Image | Text | Image | Text | Text | Text |
| Default | 0 | 1 |  | sardinetail.unity3d |  | sardinetail.unity3d | thumb_na | 0/1/2/3/4/5 | 1 | 0 |

### mt_nip

| Key | Kind | Possess | Name | MainAB | NipTex | ThumbAB | ThumbTex | Image | Attribute | Detail |
| - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Text | Name | Text | Image | Text | Image | Text | Text | Text |
| Default | 0 | 1 |  | sardinetail.unity3d |  | sardinetail.unity3d | thumb_na | 0/1/2/3/4/5 | 0 | 0 |

### mt_underhair

| Key | Kind | Possess | Name | MainAB | UnderhairTex | ThumbAB | ThumbTex | Image | Attribute | Detail |
| - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Text | Name | Text | Image | Text | Image | Text | Text | Text |
| Default | 0 | 1 |  | sardinetail.unity3d |  | sardinetail.unity3d | thumb_na | 0/1/2/3/4/5 | 0 | 0 |

### bo_nail

| Key | Kind | Possess | Name | MainManifest | MainAB | MainData | ThumbAB | ThumbTex | Image | Attribute | Detail |
| - | - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Text | Name | Text | Text | Asset | Text | Image | Text | Text | Text |
| Default | 0 | 1 |  | abdata | sardinetail.unity3d |  | sardinetail.unity3d | thumb_na | 0/1/2/3/4/5 | 0 | 0 |

### bo_nail_leg

| Key | Kind | Possess | Name | MainManifest | MainAB | MainData | ThumbAB | ThumbTex | Image | Attribute | Detail |
| - | - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Text | Name | Text | Text | Asset | Text | Image | Text | Text | Text |
| Default | 0 | 1 |  | abdata | sardinetail.unity3d |  | sardinetail.unity3d | thumb_na | 0/1/2/3/4/5 | 0 | 0 |

### mt_pattern

| Key | Kind | Possess | Name | MainAB | MainTex | ThumbAB | ThumbTex | Image | Attribute | Detail |
| - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Text | Name | Text | Image | Text | Image | Text | Text | Text |
| Default | 0 | 1 |  | sardinetail.unity3d |  | sardinetail.unity3d | thumb_na | 0 | 0 | 0 |

### mt_hairgloss

| Key | Kind | Possess | Name | MainAB | MainTex | ThumbAB | ThumbTex | Image | Attribute | Detail |
| - | - | - | - | - | - | - | - | - | - | - |
| Type | Text | Text | Name | Text | Image | Text | Image | Text | Text | Text |
| Default | 0 | 1 |  | sardinetail.unity3d |  | sardinetail.unity3d | thumb_na | 0/1/2/3/4/5 | 0/1/2/3/4/5 | 0/1/2/3/4/5 |

# Referencing original asset

Basically *AB keys are fixed to `sardintail.unity3d` to redirect `AssetBundle.LoadAsset` call to package resource.

By assigning it to the original (ILLGAMES made) asset bundle, ColorMask or MainTex mod can be made.

# Mod identity

A mod is identified by its `packageId` which is described in [Naming convention of package](#Naming-convention-of-package) and its relative path from package root.

So example mod in [Name](#Name) is identified as `sample:mt_face_detail/Your mod name`.

And examples in [Text](#Text) are these;

* example-package:co_top/males/mod for male1
* example-package:co_top/males/mod for male2
* example-package:co_top/males/mod for male3
* example-package:co_top/females/mod for female1
* example-package:co_top/females/mod for female2
* example-package:co_top/females/mod for female3

By changing directory structure in package without conversion, save file made in previous versions may lost compatibility.

# Migration between versions

To migrate old save made in before structure changed version, place a `softmig.json` at package root.

Content of `softmig.json` should have following struction:

(package version when structure change occurs) : *(old mod id):(new mod id)

for example:
```json
{
  "1.0.1":
  {
    "co_top/mod for male1" : "co_top/males/mod for male1",
    "co_top/mod for male2" : "co_top/males/mod for male2",
    "co_top/mod for male3" : "co_top/males/mod for male3"
  }
}
```

# Migration from hard mods

To migrate old save made in hard mod environment, place a `hardmig.json` at package root.

Content of `hardmig.json` should have following struction:

(Category) {
  *(list id which you assigned in hard mod) : { "ModId": (corresponding mod id in package), "Version": (your package version) }
}

for example:
```json
{
  "mt_face_detail" {
    "100000": { "ModId": "mt_face_detail/Your mod name", "Version": "1.0.0" }
  }
}
```

Mod id in `hardmig.json` is adjusted by `softmig.json`, so you may need to write `hardmig.json` only once for your initiali package release. 