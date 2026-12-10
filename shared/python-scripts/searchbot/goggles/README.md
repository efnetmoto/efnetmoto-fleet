# no_pinterest.goggle

Vendored verbatim from
<https://github.com/brave/goggles-quickstart/blob/main/goggles/no_pinterest.goggle>
(Brave's official example "No Pinterest" goggle).

## Why vendored

The searchbot sends this file's contents inline as the Brave Web Search API
`goggles` query parameter. Selection is configuration, not code: `BRAVE_GOGGLES`
(rendered from `environment_variables` in
`ansible/host_vars/localhost/pompone.yml`) names this file's path inside the
container, and `searchbot.py` reads whatever file the env var points at on
startup. Unset/cleared means no goggle at all; the value can also be a hosted
URL or inline rules instead of a path.

Inline rules need no hosted copy and no `search.brave.com/goggles/create`
registration, and vendoring pins the rules to a reviewed version in this repo.

## Updating

Download upstream and diff; the searchbot reads whatever is in this file at
load time, so no code change is needed:

```sh
curl -fsSL \
  https://raw.githubusercontent.com/brave/goggles-quickstart/main/goggles/no_pinterest.goggle \
  -o shared/python-scripts/searchbot/goggles/no_pinterest.goggle
```

Do not add custom `!` metadata lines: the file is passed inline as the goggle
definition and only the `$`/`/` rule lines and original header are exercised.

## License

The `brave/goggles-quickstart` repo publishes no LICENSE file; this is Brave's
own public example goggle (attribution header `! author: Goggles 101` retained).
