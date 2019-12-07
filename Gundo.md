# USE
https://sjl.bitbucket.io/gundo.vim/
---
安装完成后可能会出现


`GundoToggle the first time - "E117: Unknown function: gundo#GundoToggle`
---
`Gundo requires Vim to be compiled with Python 2.4+`
---
在vimrc中增加如下
```
if has('python3')
    let g:gundo_prefer_python3 = 1          " anything else breaks on Ubuntu 16.04+
endif
```
FROM: 

https://bitbucket.org/sjl/gundo.vim/issues/42/about-python3-support