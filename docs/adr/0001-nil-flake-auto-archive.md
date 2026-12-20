---
status: accepted
date: 2026-12-20
decision-makers: Nick Bathum
philosophy: >
  Editor tooling should work quietly in the background. Language servers
  should not interrupt editing with modal prompts about housekeeping that
  has one obvious answer.
---

# Let nil fetch missing flake inputs instead of prompting

## Context and Problem Statement

`nvim/ftplugin/nix.lua` starts the `nil` language server for `*.nix`
buffers. When `nil` opens a file in a flake, it reads `flake.lock` to
resolve the flake inputs (nixpkgs and so on). It uses them for completion
and evaluation. If some locked inputs are not yet in the local
`/nix/store`, and `nil.nix.flake.autoArchive` is unset, `nil` asks the
client what to do. It sends an LSP `window/showMessageRequest`, which
Neovim's built-in handler shows as a blocking numbered prompt:

```
You can enable autoArchive in lsp configuration.:
1: Fetch
2: Ignore missing ones

Type number and <Enter> (q or empty cancels):
```

The prompt showed up the first time a search (`/`) was started in a
`*.nix` file, not when the file was opened. The search is not the cause.
The request arrives in the background shortly after the server starts.
Most likely Neovim holds it until the next point where it can show a
prompt, and entering the command line is that point. This explanation is
an inference and has not been checked against Neovim's source.

The prompt became frequent after commit `353fe51`, which bumped nixpkgs
(Neovim 0.11.6 -> 0.13.0). The new `flake.lock` revisions were not yet in
the store. Every `flake.lock` update will cause the same situation again.

The question: how should missing flake inputs be handled so that editing
Nix files is not interrupted?

## Considered Options

* `autoArchive = true`: nil fetches missing inputs in the background
* `autoArchive = false`: nil never fetches and never prompts
* Leave unset and answer the prompt, or run `nix flake archive` after each lock update

## Decision Outcome

Chosen option: "`autoArchive = true`", because it removes the prompt and
keeps nil's completion for flake inputs. The fetch is the same thing
answering "1: Fetch" would do, and the inputs would almost always be
fetched by the next `nix build` or `nix develop` anyway.

Implemented in `nvim/ftplugin/nix.lua`:

```lua
settings = {
  ['nil'] = {
    nix = { flake = { autoArchive = true } },
  },
},
```

Notes on the rejected options:

* **`autoArchive = false`**: also removes the prompt, but nil cannot
  resolve inputs that are not already in the store. Completion for input
  attributes (for example `nixpkgs.lib.*`) stops working until something
  else fetches them.
* **Leave unset / manual `nix flake archive`**: needs no config change, but
  the prompt comes back after every `flake.lock` bump, and it blocks the
  editor at an unrelated moment (such as starting a search).

### Consequences

* Good, because editing `*.nix` files is no longer interrupted by a modal
  prompt.
* Good, because completion and evaluation of flake inputs keep working
  after lock updates.
* Bad, because opening a Nix file in any flake can now start network
  fetches without asking, including in flakes cloned from elsewhere with
  large or many inputs. Fetching only copies sources into the store; it
  does not build or run them.
* Neutral: this applies to every flake opened in this Neovim config, not
  only this repository. Revisit (supersede this ADR) if unattended fetches
  become a problem, for example on metered or offline machines.
