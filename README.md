# QuireMend support

QuireMend turns a static PDF in reading order into folded, nested signatures for hand bookbinding. Requires iOS or iPadOS 18 or later. [Privacy policy](PRIVACY.md) · [Support questions](https://github.com/zhlicen/quiremend-support/issues/new)

## Your first book

1. Open a PDF you have the right to print, with one book page on each PDF page. Use left-to-right reading order. Covers, front matter and blank pages count. Do not start with printer spreads or pages that have already been imposed.
2. Tap **Edit plan**. Pick your physical paper, match the inset and set the maximum sheets per new signature. A sheet has four book pages. A signature is a stack of nested sheets that folds as one unit.
3. For a fresh book, leave the finished sheet counts empty. If you have finished the beginning, enter one count per completed signature in order. Do not include a partial signature. Those page groups must be consecutive, start on PDF page 1 and contain no inserted padding.
4. Export the one-sheet fold test. Use landscape, actual size, one PDF page per side, two-sided printing with short-edge flip. Disable booklet and multiple-pages-per-side settings. Fold with 1 on the front. Check that 2 and 3 face each other upright and 4 is on the back. Printer names and feed directions differ. If the test fails, correct the printer settings before printing your book.
5. Save your chosen PDF through **Share or save PDF**. The complete book includes all signatures. The remaining file skips the finished stacks. Each pair of output pages is the front and back of one sheet. Do not skip blank sides. The assembly key is a separate reference, not part of the book.
6. Put the first sheet of each signature on the outside and nest the others in layer order. Stack the folded signatures in numerical order. Verify the sequence before sewing.

## Practice repair

Open **Try a 100-page repair**. The five completed signatures each contain four sheets. They cover 80 book pages. The remaining five sheets become one signature of three sheets and another of two. In this example **Replace a sheet** → **Find page 87** points to signature 6, sheet 3. It carries 88 and 85 on the front, 86 and 87 on the back. Export both sides together.

## Troubleshooting

- A replacement is only a match when the four page positions, paper size, scaling and inset match the original job. Enter PDF positions, not printed page labels. QuireMend cannot infer previous settings or inspect your physical book. If unsure, compare a test first.
- If the last signature has only one sheet, allow a larger maximum or remove the last finished count and reprint that signature as part of the remaining set. Up to three final blank pages can be necessary. Existing blanks in your PDF are retained.
- Use an unencrypted, static PDF up to 100 MB and 1,200 pages. Flatten annotations or forms first. Hyperlinks are not interactive in the output. Large scanned documents may require splitting on an appropriate signature boundary in the source app.
- A page is fitted into its half of a sheet with your selected inset. This is not a full-bleed or creep-compensated workflow. Compare a print with a ruler before planning a cover.
- Save all needed output before closing. The app works one session at a time. Save the assembly key and keep your original document to reconstruct a job.

For help, [open a support issue](https://github.com/zhlicen/quiremend-support/issues/new) with your device model, OS version, paper settings and a description using the practice book. GitHub requires an account. Issues are public. Do not post your PDF, personal details or sensitive documents.
