# Fix layout

## How a session works

1. Open your document in InDesign and click **Fix layout**.
2. Bleedline saves a copy next to it, `<name>_BLEEDLINE.indd`, and works
   only on that copy. The original stays untouched.
3. Each problem gets a **card**: what is wrong, where (the item is zoomed
   to and selected), and the fix, already made in the copy, with a
   before/after preview.
   - **Apply** keeps the fix. **Apply all of this kind** keeps it and every
     following fix of the same kind.
   - **Skip** discards it (you say why, so it is not proposed again).
   - **Manual** undoes it so you fix it by hand.
   - Some cards ask you to choose, when the right answer depends on your
     intent (for example which edge an item should align to).
   - **Stop** undoes the undecided fix, saves the copy and stops; the next
     Fix layout resumes from there.
4. With **Auto mode** on (Settings), fixes that are safe are applied
   without a card; you only see the ones that need a decision.
5. **Finalize** gives the copy the original's name. The original goes to
   the Trash or to an `_original` folder next to it (your choice in
   Settings). Both are closed and the final file is reopened.

If you stop halfway, the next Fix layout continues on the copy. If the
original was changed after the copy was made, Bleedline asks: **Start
over** (the old copy goes to the Trash and a new one is made) or
**Continue** on the old copy.

## What it checks

Bleedline never deletes or moves something you can see on the printed
page unless it is clearly a mistake: visible content is treated as
intentional. Invisible leftovers, misalignments and bleed problems are what
it fixes.

**Page edges and bleed**

| Check | What it means |
|---|---|
| U-BLEED | An item touches the page edge but does not reach the bleed: a white line may show after trimming. The frame is extended; if the frame reaches the bleed but its picture does not, the photo needs extending in Photoshop ([[Process images|Process-images]]). The spine between facing pages needs no bleed. |
| U-OVERBLEED | An item goes far past the bleed line: it is brought back to the bleed. |
| U-BLEEDONLY | An item sits only in the bleed strip, never on the page: it would be cut away. |
| U-SAFE | Text closer to the trim than the safety margin (5 mm), except large display text. |
| U-EDGES / U-ALIGN | Items almost, but not exactly, on a page line, a guide or each other's edge. |
| U-UNDERLAP | Two frames that should meet leave a hairline gap or overlap. |
| U-FORMAT | The document's page size or bleed differs from your publication's. |

**Leftovers and duplicates**

| Check | What it means |
|---|---|
| U-PASTEBOARD | Items left on the pasteboard, off every page. |
| U-EMPTY | Empty frames with nothing in them. |
| U-ZERO | Items with no size. |
| U-HIDDEN | An item completely covered by an opaque one above it: junk, or something that silently disappears in print. |
| U-REDUNDANT | An item whose removal changes no pixel of the page: removed only after the page is rendered without it and compared. |
| U-NEARDUP | Two copies of the same item on top of each other, almost at the same place. |
| U-LAYERS | Hidden or empty layers. |
| U-SWATCHES | Unused swatches. |

**Master pages**

| Check | What it means |
|---|---|
| U-MASTERCOPY / U-MASTERLOCAL | A master item redrawn by hand on the page instead of being shown from the master. The master item is brought back and the manual copy removed. |
| U-MASTERREPAIR | A master page that hides items of its parent master and has hand-drawn copies of them. |

**Content**

| Check | What it means |
|---|---|
| U-FONTS | Missing fonts. |
| U-LINKS | Missing or modified links. |
| U-PPI | Photos with too little resolution for print. |
| U-RGB | Photos still in RGB (Process images converts them to CMYK). |
| U-OVERSET | Text that does not fit its frame. |
| U-PREFLIGHT | Anything else InDesign's preflight profile reports. |
| U-READ | Something in the document Bleedline could not read. |
