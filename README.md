# strainlab-data

Lab-number updates for the Strain Lab app (Pennsylvania).

`pack.json` lists more batches of strains the app already knows: the THC each batch showed on a PA dispensary menu (THC + THCA added straight, the way menus print it). The app downloads this file once a day and turns each number into total THC (× 0.877).

Rules for editing `pack.json`:
- `"v"` stays `1`.
- Strain names must match the app's names exactly; unknown names are ignored.
- Numbers must be between 5 and 60, at most 20 per strain.
- A different number for the same product means a different batch. Don't add a number that's already in the app's own lab panels.
- Keep the file under 200 KB.

Nothing about the app's user is stored here or sent here.
