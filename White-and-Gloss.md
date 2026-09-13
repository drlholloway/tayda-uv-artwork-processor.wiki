# White and gloss

Tayda's printer lays down up to three things on an enclosure, in a fixed order: a **white** undercoat, the **CMYK** artwork, and a **gloss** varnish on top. In the PDF the white and gloss are spot-colour layers named `RDG_WHITE` and `RDG_GLOSS`, and the tool writes them for you. All you decide is where each one goes.

## White undercoat

CMYK ink has no white in it. Printed straight onto a black or coloured powder coat, the artwork sinks into the enclosure colour — reds go brown, light colours vanish. A layer of white ink underneath gives the colours something to sit on.

`-white` on the command line, or **w** in the interface, chooses where the white goes:

| Mode | What it does | Use it when |
|---|---|---|
| `auto` (default) | White under every opaque pixel of the artwork; none under transparent ones | The artwork has a transparent background and you want the enclosure colour to show through around it |
| `full` | White floods the whole side | The artwork fills the side, or you want a solid white ground under it |
| `none` | No white layer | Printing on a white enclosure |

`auto` follows the artwork's alpha channel exactly, including partial transparency, so a soft-edged logo gets a soft-edged undercoat. On artwork with no transparency at all — every JPEG, and any flattened PNG — `auto` and `full` produce the same result.

Decide this from the **enclosure you actually bought**. On raw aluminium or any powder coat except white, you want white under the artwork. On a white enclosure, `none`.

## Gloss varnish

`RDG_GLOSS` is a clear coat over the print. It is a **paid add-on** at Tayda, so the tool never adds it unless you ask.

`-gloss` on the command line, or **g** in the interface, chooses where it goes:

| Mode | What it does |
|---|---|
| `none` (default) | No varnish layer in the file |
| `full` | Varnish over the whole side |
| `artwork` | Varnish wherever the artwork is opaque |
| `mask` | Varnish where a separate mask image says — for coating one element |

### Gloss masks

A mask is a second image that marks where the varnish goes. On the command line, `-gloss-mask logo-only.png` implies `-gloss mask`; in the interface, press **m** on a side to attach one. A mask is per-side and overrides the global gloss setting for that side.

The mask is read as coverage:

- If it has **transparency**, its alpha channel is used: opaque areas are varnished, transparent ones are not. A copy of the logo on a transparent background works as-is.
- Otherwise its **brightness** is used: white is varnished, black is left bare, grey is in between.

The mask is scaled to the artboard on its own, so it does not have to match the artwork's pixel dimensions — but it must have the **artboard's aspect ratio**, or it would be stretched and the conversion is refused. The easiest way to get that right is to make the mask on the same canvas as the artwork. Low resolution on a mask is only a warning, since it carries coverage rather than detail.

```sh
# varnish only the logo
tayda-uv convert -e 1590B -s A -gloss-mask logo-only.png -o face.pdf face.png
```

### Gloss varnish vs gloss matte

Tayda offers the coat in two finishes. **Which one you get is not in the PDF** — you choose it in the Tayda Box Tool when you save the template. The file only says where the coat goes.

The guide is firm that large areas of gloss varnish attract fingerprints and add days to production, and that gloss matte handles large areas better. After a conversion with gloss on, the tool prints how much of the side is coated and warns above 50%:

```
wrote face.pdf — 56 × 108.5 mm, layers: RDG_WHITE → CMYK → RDG_GLOSS
gloss covers 100% of the side.
  note: the guide warns large gloss varnish areas attract fingerprints and
        add days to production. Gloss matte handles large areas better.
  choose gloss varnish or gloss matte in the Tayda Box Tool — it is not in the file.
```

That percentage is measured from the varnish layer actually written, so `artwork` reports how much of the side your artwork really covers rather than assuming all of it.

## Print order

The layers are painted White → CMYK → Gloss, which is the printer's default order and the one the guide calls "VERY IMPORTANT". The tool always writes them that way, and `tayda-uv inspect` reads the order back out of a finished file to confirm it — see [Checking the output](Checking-the-Output).

## Not supported

- **`RDG_WHITE_2`**, the White → CMYK → White mode. The guide lists it as not yet available.
- **"Print white layer twice."** This is an order option at Tayda, not something in the file.
