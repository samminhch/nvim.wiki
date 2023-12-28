## Frequently Asked Questions

### What keybind does ___?

Press `<leader>sk` (`<space>` is the leader key, by the way) to take a look at 
all the mapped keybinds Neovim has. Additionally, the `WhichKey` plugin that's 
installed will tell you what keyboard shortcuts are available as you're typing 
out the shortcut themselves.

To try it out, try starting an action like `<space>`

### How do I change my theme?

Install a theme plugin into `nvim/lua/plugins`, and follow the 
appropriate instructions to set that theme. You can disable the Everforest
theme in `nvim/lua/plugins/everforest.lua` by deleting that file.

### How do I navigate through the help documents?

`:help` Opens up the help menu, I suggest reading through it if you're new to 
Neovim. `gO` opens up the table of contents, `<ctrl>]` (or `<shift>K`) jumps to 
a subject, and `<ctrl>o` jumps back to the previous place you were at.

### How do I install ___ package for Neovim's LSP/debugger/etc..

Try running `:MasonInstall`, or `:Mason` to install packages you like :)

The keybinding for Mason is `<leader>m` by the way 😊

### How do I configure LSPs for a programming language?

LSP configurations are located in `nvim/lua/plugins/lsp.lua` at

```lua
{
    "williamboman/mason-lspconfig.nvim", -- Optional
    -- extra configuration things that you don't need to read
    config = function()
        -- ...
        mason_lspconfig.setup(vim.tbl_extend("keep", opts, {
            -- ...
            lsp_server = function()
                lspconfig.lsp_server.setup({
                    -- setup options
                })
            end
        })
    end
},
```

`:help lspconfig-all` can help you find the appropriate configurations and
setup for your language. I have these languages already set up:

- C/C++ (via. clangd)
- Java (via. [nvim-jdtls](https://github.com/mfussenegger/nvim-jdtls))
- Arduino (with C++ support)
- Lua (with NeoVim api support)
- LaTeX (via. TexLab)
- Svelte (not tested extensively)
- Angular (not tested extensively)

### Where do I submit complaints / suggestions for this project?

Feel free to [make a GitHub issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/creating-an-issue), and I'll see what I can do about it :)
