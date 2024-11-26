This is description for nvim-deck.

# Concepts

1. fast & simple
2. reducing flickering
3. the Vim way

# Overview

The nvim-deck has 4 concepts for extensibility.

1. sources
    - The source provides some of the `deck.Item`s.

2. actions
    - The action can be executed via key-mapping, `ctx.do_action(name)` or `deck.builtin.source.actions` source.

3. decorators
    - The deck buffer will be decorated powered by `nvim_buf_set_extmark` (that's amaizing!)

4. previewers
    - Show cursor-item's preview if specified view supports `preview` ui.

![nvim-deck-overview](https://github.com/user-attachments/assets/c2b3ffea-ffd8-4dcc-be87-41a980a372ba)
