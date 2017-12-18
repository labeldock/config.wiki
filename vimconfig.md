#rc
~/.vimrc

```
" Syntax Highlighting
if has(“syntax”)
    syntax on
endif

" tmux 256
if &term == "screen"
    set t_Co=256
endif

" 보이지 않는 글씨 보이기
" :set list, :set nolist
set listchars=eol:¬,tab:>·,trail:~,extends:>,precedes:<,space:␣

" 자동 들여쓰기
set autoindent
set cindent

" Tab 너비
set ts=4

" 자동 인덴트할 때 너비 (소프트탭)
set tabstop=4
set shiftwidth=4
set expandtab

" 넘버 (가릴땐 nonu)
set nu

" 컬러테마
colorscheme twilight256

" 상태바 표시를 항상한다
set laststatus=2
set statusline=\ %<%l:%v\ [%P]%=%a\ %h%m%r\ %F\

" 검색어 하이라이팅
set hlsearch

" 작업 중인 파일 외부에서 변경됬을 경우 자동으로 불러옴
set autoread

" Default mapping
let g:multi_cursor_next_key='<C-a>'

" Vundle plugin
" Plugin 'terryma/vim-multiple-cursors'
```

# commands
[VIM Commands](https://github.com/labeldock/book/wiki/vim)