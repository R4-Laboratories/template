# template Pages: the Prism frame

This branch serves the canonical Prism frame at <https://r4-laboratories.github.io/template/frame/>. It holds only `frame/`.

`frame/` is the output of the frame publisher vendored in R4-Laboratories/uor-r4 (`web/studio/foundry/frame/publish.mjs`; see `web/studio/README.md`, "The frame host"), run with terser 5.51.2 at the uor-r4 commit that `frame/current.json` names. The nine backdrop photos are the SHA-256-locked files from `web/studio/foundry-assets.lock.json`.

To republish: run `node web/studio/foundry/frame/publish.mjs <out> <uor-r4 commit>` from a uor-r4 checkout with the locked assets fetched, then replace `frame/` here with `<out>`. Module files are named by their SHA-256, so a changed frame adds new folders and moves the `current.json` pointer.
