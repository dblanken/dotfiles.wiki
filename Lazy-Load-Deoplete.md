The following will make sure deoplete doesn't take up a lot of startup time

```vim
let g:deoplete#enable_at_startup = 0
autocmd InsertEnter * call deoplete#enable()
```