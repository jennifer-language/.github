<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/jennifer-language/jennifer/main/site/logo/jennifer-wordmark-dark.svg">
    <img src="https://raw.githubusercontent.com/jennifer-language/jennifer/main/site/logo/jennifer-wordmark.svg" alt="Jennifer" width="360">
  </picture>
</p>

# Jennifer - a batteries-included programming language

Jennifer is an interpreted language for real tools: 48 built-in libraries and
72 modules - SQL, JSON / YAML / TOML / XML, HTTP client and server, mail,
crypto, MQTT, S3, MCP and more - in **one self-contained static binary**, with
no runtime to install and no dependency tree to resolve. Its design is strict
and explicit: conditions must be `bool`, conversions are spelled out, names
never shadow, and an error says where it happened.

```jennifer
use io;
use strings;

def name as string init "world";
io.printf("hello, %s!\n", strings.upper($name));
```

**[jennifer-lang.dev](https://www.jennifer-lang.dev/)** - documentation,
examples and downloads. Linux is the supported platform; unsupported macOS and
Windows builds come with every
[release](https://github.com/jennifer-language/jennifer/releases).

## The project

| Repository | What it is |
|---|---|
| [`jennifer`](https://github.com/jennifer-language/jennifer) | The interpreter (Go, plus an embeddable TinyGo build), its built-in libraries and modules, and the docs |
| [`jvc`](https://github.com/jennifer-language/jvc) | The deck manager: resolves, pins and vendors decks into a project, and publishes them |
| [`registry`](https://github.com/jennifer-language/registry) | The deck registry: the index `jvc` resolves against, and its operator CLI |
| [`grimoire`](https://github.com/jennifer-language/grimoire) | A documentation site and a printable PDF from a directory of Markdown; builds every deck's manual: [grimoire.jennifer-lang.dev](https://grimoire.jennifer-lang.dev/). Its preprocessors, maths and diagrams among them, are [`shared-plugins`](https://github.com/jennifer-language/shared-plugins), which Cantrip ships too |
| [`cantrip`](https://github.com/jennifer-language/cantrip) | Markdown slide decks: an HTML slideshow and a PDF from one file: [cantrip.jennifer-lang.dev](https://cantrip.jennifer-lang.dev/) |
| [`lore`](https://github.com/jennifer-language/lore) | A small wiki in an SQL database: Markdown, MyST and reStructuredText pages with every revision, exported as files, a site or a PDF: [lore.jennifer-lang.dev](https://lore.jennifer-lang.dev/) |
| [`academy`](https://github.com/jennifer-language/academy) | Talks that teach Jennifer, written by its users as cantrip slide decks: [academy.jennifer-lang.dev](https://academy.jennifer-lang.dev/) |
| [`website`](https://github.com/jennifer-language/website) | www.jennifer-lang.dev, served by a Jennifer program |
| [`rosetta`](https://github.com/jennifer-language/rosetta) | Jennifer solutions to [Rosetta Code](https://rosettacode.org/) tasks, each formatted, linted, run and compared with its expected output on every release |
| [`deck-template`](https://github.com/jennifer-language/deck-template) | The starting point for a new deck, and the CI layer every deck shares |

## Decks

Decks are Jennifer's packages. They are vendored into your project with
[jvc](https://jvc.jennifer-lang.dev/), never installed globally:

```sh
jvc add @deckyard/oauthext
```

```jennifer
import "@deckyard/oauthext/" as oauthext;
```

Every published deck is in the
[deck registry](https://registry.jennifer-lang.dev/browse); most are
curated and community-maintained at [Deckyard](https://github.com/deckyard)
and [Skiffyard](https://github.com/skiffyard).

## Demos

- [`demo-jsnake`](https://github.com/jennifer-language/demo-jsnake) - a
  multiplayer snake game for the Linux console, over UDP and TCP
- [`demo-micrograd`](https://github.com/jennifer-language/demo-micrograd) - a
  scalar reverse-mode autodiff engine
- [`demo-microgpt`](https://github.com/jennifer-language/demo-microgpt) - a
  char-level GPT trained on names, on a scalar autograd engine (a port of
  Karpathy's microGPT)
- [`demo-distributed`](https://github.com/jennifer-language/demo-distributed) -
  a distributed computing framework: a master schedules prioritised tasks to
  workers that find it on the local network

## Getting involved

Bug reports and pull requests are welcome in each repository. Report a
security problem privately to <security@jennifer-lang.dev>, not as a public
issue; the interpreter's
[SECURITY.md](https://github.com/jennifer-language/jennifer/blob/main/SECURITY.md)
says what a useful report holds.

Jennifer is licensed under LGPL-3.0-only.

## Trademarks

Third-party product and company names on this page and in these
repositories may be trademarks of their respective owners;
[docs/trademarks.md](https://github.com/jennifer-language/jennifer/blob/main/docs/trademarks.md)
lists the ones the Jennifer docs name. Jennifer is an independent project,
not affiliated with, sponsored or endorsed by any of them.
