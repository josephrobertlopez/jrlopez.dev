# jrlopez.dev

Source for jrlopez.dev, a static research site.

> **Status:** Live site.
>
> **Family:** Site

## Run it locally

```bash
./serve.sh   # builds the site, then serves it at http://localhost:60080
make         # builds, then runs the BDD site checks in features/
```

## How it is built

`index.json` is the single source of truth. `build/forge.py` turns it into the pages, and `features/site_coherence.feature` checks the result. `make install-hooks` adds a pre-commit hook that runs the build.
