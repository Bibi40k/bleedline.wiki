# Process images

Prepares the photos of the InDesign document in front for print, in
Photoshop, and puts each one back exactly where it was.

- **All images** goes through every photo of the document.
- **Selected image** processes only the photo whose frame is selected,
  even one already done before.

## Which images

Every placed image. These are listed in the summary but left alone:

- **Vector graphics**: logos and drawings in AI, PDF, SVG, or EPS saved
  from Illustrator. They have no resolution and print sharp at any size, so
  there is nothing to resize or extend; turning them into pixels would only
  make them worse.
- **Missing or modified links**: update them in InDesign's Links panel
  first, then run again.
- **Embedded images**: unembed them to a file if you want them processed.

## What happens to each photo

1. **Size.** Brought to 100 % at 300 ppi: enlarged with Preserve Details
   2.0 when it was placed larger than its pixels allow, or reduced when it
   has more pixels than needed. Never distorted.
2. **Cover the frame.** If the picture does not fill its frame (including
   the bleed), it is extended with Generative Expand. If Generative Fill is
   not available, Content-Aware Fill is used and the card asks you to check
   it closely.
3. **Colour.** Converted to CMYK with the colour profile of your PDF export
   preset (Settings → Publication). Grayscale stays grayscale.
4. **Your turn.** The photo stays open in Photoshop: adjust it if you
   want, then save it (Cmd+S).
5. **Back in InDesign.** Bleedline saves it in the format from Settings,
   relinks it at exactly the same place and size, and shows a before/after
   check. **Accept** keeps it; **Deny** restores the original file and
   placement.

The same file placed at clearly different sizes gets one copy per size, so
every placement ends up at 100 %.

## Formats

In **⚙ Settings → Process images**:

- **Save photos as**: Keep (the photo's own format), EPS, TIFF, JPG or PSD.
- **Save transparent images as** (cut-outs and layered files): Keep, PSD,
  TIFF or PNG: only formats that keep the transparency.

When the chosen format cannot hold the result, the photo is saved as PSD
and the card says so. Example: a colour PNG becomes CMYK, and PNG cannot be
CMYK.

## Running it again

All images skips the photos you already accepted, unless:

- the file changed since (edited or replaced), or
- the photo was resized or moved in InDesign, so it is no longer at 100 %
  or no longer covers its frame.

Photos you marked **Manual** are yours to finish and are not offered again.

## Safety

- Every photo has a safety copy until you accept or deny it.
- **Keep photo originals** (Settings) also copies each photo to an
  `_original` folder before its first change.
- If a run is interrupted (InDesign or Photoshop closed, Mac restarted),
  **Restore** puts the unfinished photo back as it was.
- **Auto mode** (Settings) saves and accepts by itself when the check is
  green; you only see the photos that need a decision.
