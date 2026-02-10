
**Current Neo-tree window mappings:**
- `o` or `<CR>` - Open file (replaces current buffer, loses focus)
- `s` - Open in horizontal split  
- `v` - Open in vertical split
- `t` - Open in new tab

Now you can press `p` in Neo-tree to preview files without losing focus. The file will open in the existing buffer but Neo-tree will stay focused.

If you want to open files in the background without switching focus at all, you can also use these approaches:

1. **Use `P` (Shift+p)** for "open keep" (opens file but keeps focus in Neo-tree):
```lua
["P"] = { "open", config = { keep_focus = true } },

Now when you press `o` or `<CR>` in Neo-tree,
the file will open in the background but Neo-tree will keep focus. Use `p` for preview mode,
or `s`/`v`/`t` for splits/tabs if you want to switch focus.


- `a` - Add a file or directory (prompts for name)

- `d` - Delete file/directory
- `r` - Rename file/directory  
- `y` - Copy to clipboard
- `x` - Cut to clipboard
- `p` - Paste from clipboard
