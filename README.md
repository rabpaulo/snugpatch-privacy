# Snugpatch: privacy policy and terms

Static pages for https://rabpaulo.github.io/snugpatch-privacy/. The source lives in `privacy-policy/` of the game's
repository; change it there and run `npm run privacy:publish`.

First time only:

```bash
gh repo create rabpaulo/snugpatch-privacy --public
npm run privacy:publish
gh api -X POST repos/rabpaulo/snugpatch-privacy/pages -f build_type=workflow
```
