# Troubleshooting

**The panel says Bleedline is not running.** Click **Start Bleedline** in
the panel, or open Bleedline from Applications.

**Fix layout / Process images are greyed out.** Open a document in
InDesign. Process images also needs at least one placed image.

**macOS keeps asking for access to the Desktop folder.** Install the
latest version: every version is signed with the same certificate, so the
answer is remembered. Then click Allow once.

**Photoshop asks "You are about to load a JavaScript file".** Open
**Plugins → Bleedline** in Photoshop once and leave the panel in your
workspace: Process images then runs Generative Expand through it without
asking.

**A photo was not processed.** Look at the summary and the log:

- *vector*: logos and drawings are left as they are on purpose;
- *link missing / modified*: update it in the Links panel;
- *done before*: already accepted; resize it in InDesign, change the file,
  or use **Selected image** to process it again;
- *by hand*: you chose Manual, or its placement (e.g. rotated at an odd
  angle) needs a person.

**The copy is older than the original.** Fix layout asks whether to start
over from the original or continue on the copy.

**Something else.** Email **bleedline@cadolino.ro** with what you did, what
you expected and what happened. The panel log (bottom of the panel) has a
**Copy** button; the error and check cards have one too.
