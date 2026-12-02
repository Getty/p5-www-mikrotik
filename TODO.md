# WWW::MikroTik — Implementation plan

> History, superseded by README/POD. The code is the truth; this file is not in the
> tarball.

A very simple Perl wrapper around the RouterOS REST API, following the pattern of
[`WWW::Hetzner`](../p5-www-hetzner/) — but deliberately without its machinery:
**one class**, no entity layer, no IO role, no CLI.

- **API docs:** https://help.mikrotik.com/docs/spaces/ROS/pages/47579162/REST+API
  — digest with all examples in `.claude/skills/www-mikrotik-core/references/rest-api.md`
- **Base URL:** `https://<host>/rest` (www-ssl, default) · `http://<host>/rest` from RouterOS 7.9
- **Auth:** HTTP Basic with a console user
- **Peculiarities:** all values are strings · `.id` = `*<hex>` · PUT = add, POST = command ·
  60 s timeout, no streaming commands

Board for it: `karr board` (each phase is a ticket).

---

## Phase 0 — Foundation ✅

- [x] `dist.ini` (`[@Author::GETTY]`, `name = WWW-MikroTik`)
- [x] `cpanfile`, `Changes`, `.gitignore`, `LICENSE`, `README.md`
- [x] `lib/WWW/MikroTik.pm` Stub + `t/00-load.t`
- [x] `.claude/` — agents, rules, skills (`www-mikrotik-core` + skilletor installs), `skills:` in the agent frontmatter
- [x] `git init`, karr board
- [ ] First commit (done by the maintainer)

## Phase 1 — Client class `WWW::MikroTik`

One Moo class, `namespace::clean`, `Log::Any` for debug logging.

**Attributes** (all `ro`, Types::Standard):

| Attribute | Type | Default | Purpose |
|---|---|---|---|
| `host` | Str, required | — | Router address (IP or hostname) |
| `user` | Str | `'admin'` | Console user |
| `password` | Str | `''` | Console password (RouterOS default: empty) |
| `scheme` | Enum[https,http] | `'https'` | `http` only for tests/lab |
| `port` | Maybe[Int] | undef | set only when not the standard port |
| `verify_ssl` | Bool | `1` | `0` for self-signed lab routers |
| `timeout` | Int | `60` | LWP timeout; RouterOS aborts on its own after 60 s |
| `base_url` | lazy | `"$scheme://$host[:$port]/rest"` | Builder `_build_base_url` |
| `ua` | lazy | `LWP::UserAgent->new(...)` | **the test seam** — anything with `request($req)` → `HTTP::Response` |
| `_json` | lazy | `JSON::MaybeXS->new(canonical => 1, convert_blessed => 1, utf8 => 1)` | |

**Core:** `request($method, $path, $body, %query)`

- [x] Normalize the path: force a leading `/`, `.id` values (`*1A`) are percent-encoded as one path segment by `set`/`remove`
      (originally planned unchanged), `base_url . $path`
- [x] `%query` → query string (`URI->query_form`); `.proplist` as arrayref → `join ','`
- [x] Body (hashref) → JSON, `Content-Type: application/json`
- [x] Basic Auth via `$req->authorization_basic($user, $password)`
- [x] Response: empty body → `undef`; otherwise `decode_json`
- [x] Errors (status ≥ 300; redirects are never followed): read JSON `{error,message,detail}`, otherwise the status line;
      `croak 'WWW::MikroTik: '.$status.' '.$message.(': '.$detail)` — no error object
- [x] `Log::Any`: `debug` for request line and body, `info` for `METHOD path -> status`

**HTTP verbs** (one line each on top of `request`):

- [x] `get($path, %query)` · `put($path, \%data)` · `patch($path, \%data)` ·
      `delete($path)` · `post($path, \%data)`

**RouterOS verbs** (the actual API for users):

- [x] `list($path, %filter)` → `get`
- [x] `add($path, %data)` → `put`, returns the new record
- [x] `set($path, $id, %data)` → `patch("$path/$id")`
- [x] `remove($path, $id)` → `delete("$path/$id")`
- [x] `cmd($path, %args)` → `post`; pass arrayref values (e.g. `.proplist`) through unchanged
- [x] `print($path, proplist => \@, query => \@, %args)` → `cmd("$path/print", '.proplist' => …, '.query' => …)`

**Do not build:** boolean/number conversion (RouterOS returns and accepts strings —
`"true"`/`"false"` are the contract), entity classes, retry, pagination (does not exist).

**POD** inline (`=attr`/`=method`, `# ABSTRACT:`), SYNOPSIS = the example from the
skill `www-mikrotik-core`.

## Phase 2 — Tests (without a router)

- [x] `t/lib/Test/WWW/MikroTik/MockUA.pm` — Moo class with `request($http_request)`:
      route hash `"METHOD /rest/path" => hashref | arrayref | HTTP::Response | CODE`,
      records every request (`requests` arrayref) for assertions on method, URL,
      headers, body bytes
- [x] `t/10-request.t` — URL building (query, `.id` in the path, port, scheme), Basic auth header,
      Content-Type, canonical body JSON
- [x] `t/20-verbs.t` — each verb → correct method + path; `add` is PUT, `set` is PATCH
- [x] `t/30-responses.t` — list/object/empty; errors croak with status, message, detail
      (fixtures 1:1 from `references/rest-api.md`)
- [x] `t/40-print.t` — `.proplist` string vs. list, `.query` stack unchanged
- [x] optional `t/90-live.t` — only when `MIKROTIK_TEST_HOST` (+ `_USER`/`_PASSWORD`) is
      set, otherwise `skip_all`; **read-only calls only** (`/system/resource/print`)

## Phase 3 — Release preparation

- [x] `Changes` complete under `{{$NEXT}}`
- [x] Update `README.md` from the SYNOPSIS
- [x] `dzil build` + `dzil test` clean; `git status` empty (Git::GatherDir only picks up
      tracked files)
- [x] Run `www-mikrotik-release-manager`
- [ ] Release **by the maintainer only**

## Later / deliberately open

- `bin/mikrotik.pl` (MooX::Cmd) — `mikrotik get /ip/address`, `add`, `set`, `remove`,
  `cmd` — only if a need shows up
- `Net::Async::MikroTik` exists as a sister dist (`p5-net-async-mikrotik`), built on
  `build_request`/`parse_response`, without an IO role
- Helpers for the most common menus (`/ip/address`, `/ip/firewall/*`, `/interface`) —
  only as thin methods, no entity classes
