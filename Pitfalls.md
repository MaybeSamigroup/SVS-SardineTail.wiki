# Pitfalls

## Pitfall of prohibited asset bundle name

In this explanation, package structure is following;

 * ILLGames.CensoredBody-1.0.0.stp
   * bo_body.csv
   * censored_body.unity3d

and content of bo_body.csv is following;

```csv
Kind,Possess,Name,Sex,MainManifest,MainAB,MainData,ShapeAnimeAB,ShapeAnime,MainTexAB,MainTex
0,1,Censored(male),2,abdata,censored_body.unity3d,p_cm_sv_body_00,list/customshape.unity3d,cf_anmShapeBody,censored_body.unity3d,cf_body_00_t
```

### Structure of loaded mod

During game startup phase, content of bo_body.csv is translated by SardineTail and registered as bo_body category ListInfoBase with following properties;

| name | value | description |
| - | - | - |
| ID | 100000001 | Auto numbered by SardineTail |
| Kind | 0 | Left unchanged from category named csv |
| Process | 1 | Left unchanged from category named csv |
| Name | Censored(male) | Left unchanged from category named csv |
| Sex | 2 | Left unchanged from category named csv |
| MainManifest | abdata | Left unchanged from category named csv |
| MainAB | sardinetail.unity3d | Because package contains censored_body.unity3d, translated by SardineTail to trigger redirection. |
| MainData | ILLGames.CensoredBody:censored_body.unity3d:p_cm_sv_body_00 | Because package contains censored_body.unity3d, translated by SardineTail to trigger redirection. |
| ShapeAnimeAB | list/customshape.unity3d | Left unchanged from category named csv, Because package not contains list/customshape.unity3d |
| ShapeAnime | cf_anmShapeBody | Left unchanged from category named csv, Because package not contains list/customshape.unity3d |
| MainTextAB | sardinetail.unity3d | Because package contains censored_body.unity3d, translated by SardineTail to trigger redirection. |
| MainTex | ILLGames.CensoredBody:censored_body.unity3d:cf_body_00_t | Because package contains censored_body.unity3d, translated by SardineTail to trigger redirection. |

### Sequence of human model loading

Assuming body id to load was modified to 100000001 via character creation ui or SardineTail's character card extension.

1. Original code is try to load asset named `p_cm_sv_body_00` from asset bundle named `chara/body/body_00.unity3d`
2. SardineTail interrupts above and acquire definition of ListInfoBase with bo_body category and id: 100000001.
3. Because acquired ListInfoBase's MainAB is `sardinetaiil.unity3`, SardineTail load asset named `p_cm_sv_body_00` from file named `censored_body.unity3d` in package `ILLGames.CensoredBody`
4. Assuming AssetBundle type's name of file `censored_body.unity3d` is `chara/body/body_00.unity3d`, it is identical to load asset named `p_cm_sv_body_00` from asset bundle named `chara/body/body_00.unity3d`; then result in infinity loop until stack overflows.
