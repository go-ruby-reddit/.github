<p align="center">
  <img src="https://raw.githubusercontent.com/go-ruby-reddit/brand/main/social.png" alt="go-ruby-reddit" width="720">
</p>

<p align="center">
  The Ruby face of <strong>Reddit</strong> — the pure-Go, Ruby-runtime-independent
  core of the Ruby <code>reddit</code> gem, bound by rbgo as <code>require "reddit"</code>.
</p>

<p align="center">
  <a href="https://go-ruby-reddit.github.io/">Website</a> ·
  <a href="https://go-ruby-reddit.github.io/docs/">Documentation</a> ·
  <a href="https://github.com/go-reddit/reddit">Typed Go client (go-reddit)</a>
</p>

<p align="center">
  <a href="https://go-ruby-reddit.github.io/docs/"><img alt="Documentation" src="https://img.shields.io/badge/docs-mkdocs--material-9B1C2E"></a>
  <a href="https://github.com/go-ruby-reddit/reddit/blob/main/LICENSE"><img alt="License: BSD-3-Clause" src="https://img.shields.io/badge/license-BSD--3--Clause-blue"></a>
  <a href="https://go.dev/dl/"><img alt="Go 1.26.4+" src="https://img.shields.io/badge/go-1.26.4%2B-00ADD8"></a>
  <img alt="CGO-free" src="https://img.shields.io/badge/cgo-free-success">
  <img alt="Coverage 100%" src="https://img.shields.io/badge/coverage-100%25-brightgreen">
</p>

---

### Repositories

| Repo | What it is |
| --- | --- |
| [**reddit**](https://github.com/go-ruby-reddit/reddit) | A `Session` over [go-reddit/reddit](https://github.com/go-reddit/reddit): `Call("subreddit", "golang", "hot", 25)` reflects to the Go method and returns Ruby Hashes/Arrays. CGO=0, 100% coverage, 6 arches. |

### Principles

- **Ruby-idiomatic, verifiable.** Snake_case operations (`subreddit`,
  `frontpage`, `comments`), Hash/Array results, plain values in and out; a
  runnable `examples/reddit_usage.rb` exercises the real surface.
- **No Ruby-runtime dependency.** A standalone Go library and the backend an rbgo
  `method_missing` binding drives — a sibling of `go-ruby-regexp` & co.
- **BSD-3-Clause.** Independent reader-oriented client; not affiliated with,
  endorsed by, or sponsored by Reddit, Inc.
