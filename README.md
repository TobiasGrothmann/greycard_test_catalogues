# greycard_test_catalogues

Test data for [greycard #309](https://github.com/jessolmstead/greycard/issues/309): Lightroom's **Transform / Upright** corrections are lost when a Lightroom catalog is imported into [greycard](https://github.com/jessolmstead/greycard).

| | |
|---|---|
| [`sources/`](sources) | every source file: 5 raws (Fuji X-T4, X-E5), 16 copies of 4 Canon raws and 12 copies of 3 more X-E5 raws, all with their XMP sidecars; 409 synthetic TIFF charts and 20 DNG charts |
| [`test_catalogue/`](test_catalogue) | one Lightroom Classic catalog holding them with their settings (not yet the [focal-length set](#where-lightroom-gets-the-focal-length)) |
| [`exports/`](exports) | what Lightroom makes of each, as a JPEG: `<name>.lightroom.jpg`; beside it `<name>.greycard.jpg` where there is one |
| [`manifest.json`](manifest.json) | every case: its source, the settings it carries, its exports, and a note where a case is not what its name says |
| [`preview/`](preview) | the small images on this page |

## Real photos: Lightroom vs greycard

Same catalog, same crop. greycard 0.13.1 carries the crop but not the transform, so the crop lands on the uncorrected picture. Click a picture for a larger one (Lightroom's are 2000 px on the long side, greycard's full size).

| Raw | Transform in Lightroom | Lightroom | greycard 0.13.1 |
|---|---|---|---|
| [DSCF2209](sources/DSCF2209.RAF) | Manual sliders: Vertical +16, Horizontal −56, Scale 114 | <a href="exports/DSCF2209.lightroom.jpg"><img src="preview/DSCF2209.lightroom.jpg" width="300"></a> | <a href="exports/DSCF2209.greycard.jpg"><img src="preview/DSCF2209.greycard.jpg" width="300"></a> |
| [DSCF4960](sources/DSCF4960.RAF) | Upright: Guided, 4 guides | <a href="exports/DSCF4960.lightroom.jpg"><img src="preview/DSCF4960.lightroom.jpg" width="300"></a> | <a href="exports/DSCF4960.greycard.jpg"><img src="preview/DSCF4960.greycard.jpg" width="300"></a> |
| [DSCF7263](sources/DSCF7263.RAF) | Upright: Guided, 4 guides | <a href="exports/DSCF7263.lightroom.jpg"><img src="preview/DSCF7263.lightroom.jpg" width="300"></a> | <a href="exports/DSCF7263.greycard.jpg"><img src="preview/DSCF7263.greycard.jpg" width="300"></a> |
| [DSCF7272](sources/DSCF7272.RAF) | Upright: Guided, 3 guides | <a href="exports/DSCF7272.lightroom.jpg"><img src="preview/DSCF7272.lightroom.jpg" width="300"></a> | <a href="exports/DSCF7272.greycard.jpg"><img src="preview/DSCF7272.greycard.jpg" width="300"></a> |
| [DSCF7278](sources/DSCF7278.RAF) | Upright: Auto. The crop is turned −4.76° on purpose, that is not part of the Upright | <a href="exports/DSCF7278.lightroom.jpg"><img src="preview/DSCF7278.lightroom.jpg" width="300"></a> | <a href="exports/DSCF7278.greycard.jpg"><img src="preview/DSCF7278.greycard.jpg" width="300"></a> |

## Charts

Every pixel of a chart says where it came from: red is how far across, green how far down, blue a checker. Lightroom fills blank areas with white. So Lightroom's export of a chart can be read back into the exact transform it applied.

| Setting | Chart | Lightroom's export |
|---|---|---|
| none | <img src="preview/chart_a32__neutral.source.jpg" width="260"> | <img src="preview/chart_a32__neutral.lightroom.jpg" width="260"> |
| Vertical +60 | <img src="preview/chart_a32__Vp060.source.jpg" width="260"> | <img src="preview/chart_a32__Vp060.lightroom.jpg" width="260"> |

Each chart carries its Lightroom settings in its own metadata, and its name says them: `a32__Vp060_Hm020` is the 3:2 chart with Vertical +60 and Horizontal −20 (`R` Rotate, `A` Aspect, `S` Scale, `X` `Y` the offsets, `p` plus, `m` minus).

| Cases | What they are |
|---|---|
| 355 sliders | one or more Transform sliders set |
| 4 sliders and crop | the same with a crop |
| 40 neutral | nothing set, one for each kind of chart |
| 3 guides drawn | a Guided Upright drawn by hand in Lightroom; the catalog holds the guides and the transform Lightroom solved |
| 3 guides embedded | guides written into the file only; Lightroom keeps them but does not solve them |
| 24 guides traced | Guided Uprights drawn by hand along black lines on the chart, for the edge cases (two or three guides, strong, close together, other shapes); three of them cropped after the guides |

The first part of a name is the kind of chart:

| Name | Chart |
|---|---|
| `a32` `a43` `a11` | 3:2, 4:3, square |
| `s32` | 3:2 at half the size |
| `t32` | 3:2, stored on its side by its orientation tag |
| `p23` `p23s` | upright in its pixels, 1200×1800 and 600×900 |
| `f24` `f85`, `f010` to `f800` | 3:2 with that focal length (35 mm equivalent) in its EXIF |
| `lens…` `equiv…` | only the lens's focal length, only the equivalent, or two that disagree |
| `lens024` `lens085` `lens200` | only the lens's focal length, 24, 85 or 200 mm |
| `lens000` | focal length 0 |
| `equiv000lens050` | lens 50 mm and an equivalent of 0 |
| `apsc050` `ff050` | lens 50 mm and the sensor's size (focal-plane resolution) for APS-C, 23.6×15.6 mm, or full frame, 36×24 mm |
| `eos80d050` | lens 50 mm in a file that says it is from a Canon EOS 80D |
| `eos80dapsc050` | the same, with the APS-C sensor size |
| `dng…` | the 3:2 chart as a linear DNG, a raw to Lightroom: `dng024` `dng085` with that equivalent, `dnglens050` lens 50 mm only, `dngeos80d050` lens 50 mm from a "Canon EOS 80D", `dngnone` no focal length |
| `none` | no focal length, at slider values between the others |
| `hand` | the Guided Uprights drawn by hand |

The charts are 16-bit TIFFs, losslessly compressed (deflate), or uncompressed 16-bit DNGs; the exports are JPEGs, to keep this small. A JPEG shows what Lightroom did but reads back only to a few pixels; for exact numbers export the catalog again as 16-bit TIFF. `manifest.json` notes the two cases that are not quite what their name says.

## Where Lightroom gets the focal length

Vertical and Horizontal depend on the focal length. The charts above show that Lightroom goes by the 35 mm equivalent in the EXIF, and that a chart with no focal length, or with only the lens's, behaves as 35 mm. Still open: what Lightroom does when a file has the lens's focal length but no equivalent, yet the equivalent could be worked out from the sensor's size, from a camera Lightroom knows, or from a raw's maker notes. Canon raws are the real case: they never write the equivalent.

Set 3 (`"set": 3` in the manifest) asks that, each case at neutral, Vertical +40, +80, Horizontal +60 (and Vertical and Horizontal +60 on the TIFFs):

- 45 TIFF charts, 900×600, nine kinds (the table above): sensor size, camera, both, lens only at 24, 85 and 200 mm, and focal lengths of 0.
- 20 DNG charts: the same chart as a raw. `dng024` and `dng085` are the controls and should follow the TIFFs' law. The DNGs are an experiment: they were checked with exiftool only.
- 16 Canon raws: four CC0 raws from [raw.pixls.us](https://raw.pixls.us), each copied once per setting, the settings in an `.xmp` beside it. The raws are as downloaded; none has a 35 mm equivalent.
- 12 Fuji raws: three X-E5 frames of one subject at three focal lengths, copied the same way. These do carry the 35 mm equivalent: they test the law on real raws across focal lengths. Their serial numbers are taken out; nothing else is changed.

| Prefix | Camera | Sensor | Lens |
|---|---|---|---|
| `canon_t3_018` | EOS Rebel T3 | APS-C | 18 mm |
| `canon_350d_160` | EOS 350D | APS-C | 160 mm |
| `canon_5d2_028` | EOS 5D Mark II | full frame | 28 mm |
| `canon_r_085` | EOS R | full frame | 85 mm |
| `fuji_016` | X-E5 | APS-C | 16 mm (24 mm equivalent) |
| `fuji_037` | X-E5 | APS-C | 36.5 mm (55 mm equivalent) |
| `fuji_055` | X-E5 | APS-C | 55 mm (83 mm equivalent) |

The manifest gives each case's EXIF and what it asks; for the Canon raws the download and licence, for the Fuji raws what was taken out.

Still wanted: a Fujifilm raw from a manual lens that records no focal length, and one longer than 85 mm equivalent.

Exports are made as the existing ones were: JPEG, sRGB, named `<name>.lightroom.jpg`; charts at full size, raws 2000 px on the long side.

## Try it

```sh
# report only; add --write to import
greycard library import-lightroom test_catalogue/test_catalogue.lrcat --root sources=sources
```

In Lightroom: open the `.lrcat`. It was written by Lightroom Classic 16.0.1; older versions may refuse it.

## Good to know

- Lightroom's previews and side folders are left out; it rebuilds them.
- Everything here, photos included, is under the [MIT license](LICENSE).
