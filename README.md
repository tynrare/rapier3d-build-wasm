# rapier3d-build-wasm

Prebuilt [Rapier3D](https://rapier.rs) JavaScript/WASM package copied from a local `rapier.js` build.

## Update from upstream build

From the playbox repo:

```bash
node scripts/copy-rapier3d.mjs
cd ../rapier3d-build-wasm
git add -A && git commit -m "Rebuild Rapier3D WASM"
npm version patch
git push && git push --tags
```

Then in playbox, bump the dependency tag and run `npm install`.
