The primary notes on development of this repository is included in the README. This page contains notes on tips and tricks for developing on the Spellcheck GitHub Action. I mostly write these for myself, since I cannot always remember all the small things.

# Building the Docker image for DockerHub

```bash
docker build -t jonasbn/github-action-spellcheck:latest .
```

With release 0.15.0 a multi-stage build was introduced, so it is possible to specify what languages should be supported by `aspell`.

```bash
docker build -t jonasbn/github-action-spellcheck:latest --build-arg SPELLCHECK_LANGS="en,fr,hr" .
```

The idea is to separate the action core image from the language layer. The default languages are:

- `en`
- `de`

Additional languages supported by `aspell` are:

- `am`
- `ar`
- `bg`
- `bn`
- `br`
- `ca`
- `cs`
- `cy`
- `da`
- `el`
- `eo`
- `es`
- `et`
- `eu`
- `fa`
- `fo`
- `fr`
- `ga`
- `gl-minimos`
- `gu`
- `he`
- `hi`
- `hr`
- `hsb`
- `hu`
- `hy`
- `is`
- `it`
- `kk`
- `kn`
- `ku`
- `lt`
- `lv`
- `ml`
- `mr`
- `nl`
- `no`
- `or`
- `pa`
- `pl`
- `pt-br`
- `pt-pt`
- `ro`
- `ru`
- `sk`
- `sl`
- `ta`
- `te`
- `sv`
- `tl`
- `uk`
- `uz`
