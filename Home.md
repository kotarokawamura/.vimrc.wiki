scriptencoding utf-8

" =================================================================
" 1. エンコーディング・基本設定・パフォーマンス
" =================================================================
set encoding=utf-8
set fileencodings=utf-8,euc-jp,sjis,cp932,iso-2022-jp
set fileformats=unix,dos,mac
set ambiwidth=single

set hidden
set autoread
set nowritebackup
set nobackup
set noswapfile
set backspace=indent,eol,start
set updatetime=100 " LSP応答・GitGutter・単語ハイライトを高速化 (0.1秒)
set timeoutlen=500
set ttimeoutlen=10 " EscやAltキーの待ち時間を極小化
set synmaxcol=300  " 長い行での描画遅延を防止
set history=350

if has('persistent_undo')
  let s:undo_dir = expand('~/.vim/undo')
  if !isdirectory(s:undo_dir)
    call mkdir(s:undo_dir, 'p')
  endif
  let &undodir = s:undo_dir
  set undofile
endif

" =================================================================
" 2. プラグイン管理 (vim-plug)
" =================================================================
call plug#begin('~/.vim/plugged')
Plug 'junegunn/vim-plug'
Plug 'junegunn/fzf'
Plug 'junegunn/fzf.vim'
Plug 'preservim/nerdtree'
Plug 'preservim/tagbar'
Plug 'rust-lang/rust.vim'

" LSP & 自動補完 (vim-lsp + asyncomplete + fzf連携)
Plug 'prabirshrestha/async.vim'
Plug 'prabirshrestha/vim-lsp'
Plug 'mattn/vim-lsp-settings'
Plug 'prabirshrestha/asyncomplete.vim'
Plug 'prabirshrestha/asyncomplete-lsp.vim'
Plug 'prabirshrestha/asyncomplete-buffer.vim'
Plug 'prabirshrestha/asyncomplete-file.vim'

" スニペット & 括弧自動補完 (yasnippet + electric-pair-mode 相当)
Plug 'hrsh7th/vim-vsnip'
Plug 'hrsh7th/vim-vsnip-integ'
Plug 'cohama/lexima.vim'

" Git差分・インデント縦線・キーガイド (diff-hl / indent-bars / which-key 相当)
Plug 'airblade/vim-gitgutter'
Plug 'Yggdroot/indentLine'
Plug 'liuchengxu/vim-which-key'

" 辞書・翻訳・その他
Plug 'thinca/vim-ref'
Plug 'mfumi/ref-dicts-en'
Plug 'tyru/vim-altercmd'
Plug 'mattn/webapi-vim'
Plug 'mattn/excitetranslate-vim'
Plug 'miyakogi/vim-dartanalyzer'
call plug#end()

filetype plugin indent on
syntax enable

" =================================================================
" 3. TrueColor & 黒背景に映えるグリーン基調・RustRover風ハイライト
" =================================================================
if has('termguicolors')
  if !has('gui_running') && !has('win32')
    let &t_8f = "\<Esc>[38;2;%lu;%lu;%lum"
    let &t_8b = "\<Esc>[48;2;%lu;%lu;%lum"
    let &t_Cs = "\e[4:3m"
    let &t_Ce = "\e[4:0m"
    let &t_8u = "\e[58;2;%lu;%lu;%lum"
  endif
  set termguicolors
endif

set background=dark
set number
set cursorline
set signcolumn=yes
set showmatch
set matchtime=0
set laststatus=2
set showcmd
set wildmenu
set wildmode=longest:full,full
set title
set noerrorbells
set visualbell t_vb=
set scrolloff=5
set sidescrolloff=5
set splitbelow
set splitright
set fillchars+=vert:│

function! s:apply_init_el_highlights() abort
  highlight Normal       cterm=NONE ctermbg=NONE guibg=NONE ctermfg=252 guifg=#bcbec4
  highlight NonText      cterm=NONE ctermbg=NONE guibg=NONE ctermfg=239 guifg=#43454a
  highlight EndOfBuffer  cterm=NONE ctermbg=NONE guibg=NONE ctermfg=239 guifg=#43454a
  highlight LineNr       cterm=NONE ctermbg=NONE guibg=NONE ctermfg=241 guifg=#5a5d63
  highlight CursorLineNr cterm=bold ctermbg=NONE guibg=NONE ctermfg=255 guifg=#e8eaed gui=bold
  highlight CursorLine   cterm=NONE ctermbg=NONE guibg=NONE
  highlight SignColumn   cterm=NONE ctermbg=NONE guibg=NONE
  highlight VertSplit    cterm=NONE ctermbg=NONE guibg=NONE ctermfg=238 guifg=#323438

  highlight StatusLine   cterm=NONE ctermbg=235 ctermfg=250 gui=NONE guibg=#1e1f22 guifg=#abb2bf
  highlight StatusLineNC cterm=NONE ctermbg=233 ctermfg=240 gui=NONE guibg=#141517 guifg=#5a5d63

  highlight Visual       cterm=NONE ctermbg=24  gui=NONE guibg=#214283
  highlight MatchParen   cterm=bold ctermbg=237 ctermfg=79  gui=bold guibg=#35373b guifg=#73c991
  highlight Search       cterm=NONE ctermbg=95  ctermfg=255 gui=NONE guibg=#4d3a1a guifg=#e5c07b
  highlight IncSearch    cterm=bold ctermbg=209 ctermfg=235 gui=bold guibg=#d19a66 guifg=#1e1f22

  highlight Comment      cterm=NONE ctermfg=242 gui=italic guifg=#6e7681
  highlight Include      cterm=NONE ctermfg=108 gui=NONE   guifg=#85b891
  highlight PreProc      cterm=NONE ctermfg=108 gui=NONE   guifg=#85b891
  highlight Define       cterm=NONE ctermfg=108 gui=NONE   guifg=#85b891
  highlight Macro        cterm=NONE ctermfg=115 gui=NONE   guifg=#6cb6ff

  highlight String       cterm=NONE ctermfg=71  gui=NONE   guifg=#6aab73
  highlight Character    cterm=NONE ctermfg=71  gui=NONE   guifg=#6aab73

  highlight Constant     cterm=NONE ctermfg=140 gui=italic guifg=#c77dbb
  highlight Number       cterm=NONE ctermfg=73  gui=NONE   guifg=#56b6c2
  highlight Boolean      cterm=NONE ctermfg=173 gui=NONE   guifg=#cf8e6d
  highlight Float        cterm=NONE ctermfg=73  gui=NONE   guifg=#56b6c2

  highlight Identifier   cterm=NONE ctermfg=252 gui=NONE   guifg=#bcbec4
  highlight Function     cterm=NONE ctermfg=74  gui=NONE   guifg=#56a8f5

  highlight Statement    cterm=NONE ctermfg=173 gui=NONE   guifg=#cf8e6d
  highlight Conditional  cterm=NONE ctermfg=173 gui=NONE   guifg=#cf8e6d
  highlight Repeat       cterm=NONE ctermfg=173 gui=NONE   guifg=#cf8e6d
  highlight Label        cterm=NONE ctermfg=108 gui=NONE   guifg=#85b891
  highlight Operator     cterm=NONE ctermfg=250 gui=NONE   guifg=#9da5b4
  highlight Keyword      cterm=NONE ctermfg=173 gui=NONE   guifg=#cf8e6d
  highlight Exception    cterm=NONE ctermfg=173 gui=NONE   guifg=#cf8e6d
  highlight StorageClass cterm=NONE ctermfg=173 gui=NONE   guifg=#cf8e6d

  highlight Type         cterm=NONE ctermfg=79  gui=NONE   guifg=#4ec9b0
  highlight Structure    cterm=NONE ctermfg=79  gui=NONE   guifg=#4ec9b0
  highlight Typedef      cterm=NONE ctermfg=79  gui=NONE   guifg=#4ec9b0

  highlight Special      cterm=NONE ctermfg=108 gui=NONE   guifg=#85b891
  highlight SpecialChar  cterm=NONE ctermfg=173 gui=NONE   guifg=#cf8e6d
  highlight Todo         cterm=bold ctermbg=NONE ctermfg=114 gui=bold guibg=NONE guifg=#85b891

  highlight rustKeyword       cterm=NONE ctermfg=173 gui=NONE   guifg=#cf8e6d
  highlight rustStorage       cterm=NONE ctermfg=173 gui=NONE   guifg=#cf8e6d
  highlight rustModPath       cterm=NONE ctermfg=115 gui=NONE   guifg=#73b7a8
  highlight rustModPathSep    cterm=NONE ctermfg=244 gui=NONE   guifg=#6e7681
  highlight rustEnumVariant   cterm=NONE ctermfg=140 gui=italic guifg=#c77dbb
  highlight rustAttribute     cterm=NONE ctermfg=180 gui=NONE   guifg=#b3ae60
  highlight rustDerive        cterm=NONE ctermfg=180 gui=NONE   guifg=#b3ae60
  highlight rustDeriveTrait   cterm=NONE ctermfg=79  gui=NONE   guifg=#4ec9b0
  highlight rustLifetime      cterm=NONE ctermfg=73  gui=italic guifg=#56b6c2

  highlight Pmenu        cterm=NONE ctermbg=235 ctermfg=251 gui=NONE guibg=#1e1f22 guifg=#bcbec4
  highlight PmenuSel     cterm=bold ctermbg=24  ctermfg=255 gui=bold guibg=#214283 guifg=#ffffff
  highlight PmenuSbar    ctermbg=236 guibg=#2b2d30
  highlight PmenuThumb   ctermbg=240 guibg=#4e5157
  highlight PmenuKind    cterm=NONE ctermbg=235 ctermfg=108 gui=NONE guibg=#1e1f22 guifg=#85b891
  highlight PmenuExtra   cterm=NONE ctermbg=235 ctermfg=242 gui=NONE guibg=#1e1f22 guifg=#6e7681

  highlight lspInlayHintsType      cterm=NONE ctermbg=NONE ctermfg=241 gui=NONE guibg=NONE guifg=#5a5d63
  highlight lspInlayHintsParameter cterm=NONE ctermbg=NONE ctermfg=241 gui=NONE guibg=NONE guifg=#5a5d63

  highlight LspErrorHighlight       cterm=undercurl gui=bold,undercurl guifg=#f75464 guibg=#361c1e guisp=#f75464 ctermbg=52  ctermfg=203
  highlight LspWarningHighlight     cterm=undercurl gui=bold,undercurl guifg=#e0bb65 guibg=#332b17 guisp=#e0bb65 ctermbg=58  ctermfg=228
  highlight LspInformationHighlight cterm=undercurl gui=undercurl      guifg=#56a8f5 guibg=NONE    guisp=#56a8f5 ctermfg=117
  highlight LspHintHighlight        cterm=undercurl gui=undercurl      guifg=#85b891 guibg=NONE    guisp=#85b891 ctermfg=108

  highlight LspErrorText            cterm=bold gui=bold guifg=#f75464 ctermfg=203 ctermbg=NONE guibg=NONE
  highlight LspWarningText          cterm=bold gui=bold guifg=#e0bb65 ctermfg=228 ctermbg=NONE guibg=NONE
  highlight LspInformationText      cterm=bold gui=bold guifg=#56a8f5 ctermfg=117 ctermbg=NONE guibg=NONE
  highlight LspHintText             cterm=bold gui=bold guifg=#85b891 ctermfg=108 ctermbg=NONE guibg=NONE

  highlight GitGutterAdd    guifg=#6aab73 ctermfg=71  ctermbg=NONE guibg=NONE
  highlight GitGutterChange guifg=#e0bb65 ctermfg=228 ctermbg=NONE guibg=NONE
  highlight GitGutterDelete guifg=#f75464 ctermfg=203 ctermbg=NONE guibg=NONE

  highlight Directory       cterm=NONE ctermfg=108 gui=NONE guifg=#85b891
  highlight NERDTreeDir     cterm=NONE ctermfg=108 gui=NONE guifg=#85b891
  highlight NERDTreeUp      cterm=NONE ctermfg=242 gui=NONE guifg=#6e7681
  highlight NERDTreeHelp    cterm=NONE ctermfg=242 gui=NONE guifg=#6e7681

  highlight SymbolOverlay1 ctermbg=24  guibg=#214283 guifg=#ffffff gui=bold
  highlight SymbolOverlay2 ctermbg=22  guibg=#244f36 guifg=#ffffff gui=bold
  highlight SymbolOverlay3 ctermbg=95  guibg=#5c3d5c guifg=#ffffff gui=bold
  highlight SymbolOverlay4 ctermbg=58  guibg=#5e491e guifg=#ffffff gui=bold
endfunction

augroup MyColors
  autocmd!
  autocmd ColorScheme,VimEnter,Syntax * call s:apply_init_el_highlights()
  autocmd ModeChanged *:[vV\x16]* set nocursorline
  autocmd ModeChanged [vV\x16]*:* set cursorline
augroup END
call s:apply_init_el_highlights()

" Windowsのパス区切り(\)を考慮したスマートステータスライン
function! SmartFilePath() abort
  let l:file = tr(expand('%:p'), '\', '/')
  if empty(l:file) | return '%b' | endif
  let l:git_dir = finddir('.git', expand('%:p:h') . ';')
  if !empty(l:git_dir)
    let l:root = tr(fnamemodify(l:git_dir, ':p:h:h'), '\', '/')
    let l:proj = fnamemodify(l:root, ':t')
    let l:rel = substitute(l:file, '^' . escape(l:root, '\') . '/', '', '')
    return '[' . l:proj . '] ' . l:rel
  endif
  return expand('%:~:.')
endfunction

set statusline=%<\ %{SmartFilePath()}\ %m%r%h%w%=%{&fenc!=''?&fenc:&enc}\ [%{&ff}]\ %y\ \ %l/%L:%c\ (%p%%)\

" =================================================================
" 4. インデント・検索・クリップボード・Shift選択
" =================================================================
if has('clipboard')
  set clipboard=unnamedplus,unnamed
endif

set guioptions-=a

set mouse=a
if has('mouse_sgr')
  set ttymouse=sgr
endif

nnoremap <silent> <Esc>[I <Nop>
nnoremap <silent> <Esc>[O <Nop>
inoremap <silent> <Esc>[I <Nop>
inoremap <silent> <Esc>[O <Nop>
cnoremap <silent> <Esc>[I <Nop>
cnoremap <silent> <Esc>[O <Nop>

if !has('gui_running')
  execute "set <S-Up>=\e[1;2A"
  execute "set <S-Down>=\e[1;2B"
  execute "set <S-Right>=\e[1;2C"
  execute "set <S-Left>=\e[1;2D"
  execute "set <S-Home>=\e[1;2H"
  execute "set <S-End>=\e[1;2F"
  execute "set <M-.>=\e."
  execute "set <M-i>=\ei"
  execute "set <M-n>=\en"
  execute "set <M-p>=\ep"
  execute "set <M-h>=\eh"
endif
set selectmode=key
set keymodel=startsel,stopsel

set shiftwidth=2 tabstop=2 softtabstop=2 expandtab autoindent smartindent
augroup FileTypeIndent
  autocmd!
  autocmd FileType c,cpp,rust,python,php setlocal shiftwidth=4 tabstop=4 softtabstop=4
  autocmd FileType sh,dart setlocal shiftwidth=2 tabstop=2 softtabstop=2
augroup END

let g:indentLine_char = '│'
let g:indentLine_defaultGroup = 'NonText'
let g:indentLine_fileTypeExclude = ['help', 'nerdtree', 'tagbar', 'qf']

set hlsearch incsearch wrapscan ignorecase smartcase
set tags=.tags;
set path+=..,/usr/share/dpkg,;

" =================================================================
" 5. トラックパッド ダブルタップ範囲選択 & Shift+クリック選択
" =================================================================
let s:tap_anchor = []
let s:last_tap_time = 0.0
let s:last_tap_pos = []

function! s:trackpad_tap_handler() abort
  execute "normal! \<LeftMouse>"
  let l:now = reltimefloat(reltime())
  let l:pos = [line('.'), col('.')]

  if (l:now - s:last_tap_time) < 0.45 && l:pos == s:last_tap_pos
    let s:tap_anchor = l:pos
    let s:last_tap_time = 0.0
    normal! v
    echo '★始点をセットしました！2本指スクロールして終点をタップしてください'
    return
  endif

  if !empty(s:tap_anchor) && l:pos == s:last_tap_pos
    let s:tap_anchor = []
    let s:last_tap_time = l:now
    let s:last_tap_pos = l:pos
    if mode() =~# '[vV\x16]' | execute "normal! \<Esc>" | endif
    echo '選択を解除しました'
    return
  endif

  if !empty(s:tap_anchor)
    let s:last_tap_time = l:now
    let s:last_tap_pos = l:pos
    if mode() =~# '[vV\x16]' | execute "normal! \<Esc>" | endif
    call cursor(s:tap_anchor[0], s:tap_anchor[1])
    normal! v
    call cursor(l:pos[0], l:pos[1])
    echo '★範囲を更新しました（別の場所タップで伸縮 / 同じ場所タップや Esc で解除）'
    return
  endif

  let s:last_tap_time = l:now
  let s:last_tap_pos = l:pos
  if mode() =~# '[vV\x16]' | execute "normal! \<Esc>" | endif
endfunction

function! s:trackpad_shift_click() abort
  let l:beg = !empty(s:tap_anchor) ? s:tap_anchor : [line('.'), col('.')]
  if mode() =~# '[vV\x16]'
    normal! o
    let l:beg = [line('.'), col('.')]
    execute "normal! \<Esc>"
  endif
  execute "normal! \<LeftMouse>"
  let l:pos = [line('.'), col('.')]
  let s:tap_anchor = l:beg
  let s:last_tap_pos = l:pos
  call cursor(l:beg[0], l:beg[1])
  normal! v
  call cursor(l:pos[0], l:pos[1])
  echo '★Shift選択：範囲を更新しました'
endfunction

nnoremap <silent> <LeftMouse> :<C-u>call <SID>trackpad_tap_handler()<CR>
vnoremap <silent> <LeftMouse> :<C-u>call <SID>trackpad_tap_handler()<CR>
nnoremap <silent> <S-LeftMouse> :<C-u>call <SID>trackpad_shift_click()<CR>
vnoremap <silent> <S-LeftMouse> :<C-u>call <SID>trackpad_shift_click()<CR>

augroup ResetTapAnchor
  autocmd!
  autocmd TextYankPost * let s:tap_anchor = []
augroup END
nnoremap <silent> <Esc> :<C-u>let s:tap_anchor = []<CR>:nohlsearch<CR><Esc>

" =================================================================
" 6. ペースト時の「相対インデント自動整形」 & F9 コピペ用クリーン表示トグル
" =================================================================
function! s:paste_relative_indent(cmd) abort
  let l:reg_text = getreg(v:register)
  let l:lines = split(l:reg_text, "\n")
  if len(l:lines) <= 1 || strlen(l:reg_text) > 5000 || &buftype !=# ''
    execute 'normal! "' . v:register . a:cmd
    return
  endif
  if &filetype =~# '^\(c\|cpp\|rust\|python\|php\|sh\|dart\|javascript\|typescript\|html\|css\|vim\|lua\|go\)$'
    try
      execute 'normal! "' . v:register . (a:cmd ==# 'p' ? ']p' : '[p')
      return
    catch
    endtry
  endif
  execute 'normal! "' . v:register . a:cmd
endfunction

nnoremap <silent> p :<C-u>call <SID>paste_relative_indent('p')<CR>
nnoremap <silent> P :<C-u>call <SID>paste_relative_indent('P')<CR>

let s:clean_copy_mode = 0
function! s:toggle_clean_copy_view() abort
  let s:clean_copy_mode = !s:clean_copy_mode
  if s:clean_copy_mode
    set nonumber norelativenumber signcolumn=no
    silent! GitGutterDisable
    silent! IndentLinesDisable
    echo 'Clean copy mode: ON (コピペ用・装飾オフ)'
  else
    set number signcolumn=yes
    silent! GitGutterEnable
    silent! IndentLinesEnable
    echo 'Clean copy mode: OFF (通常表示)'
  endif
endfunction
nnoremap <silent> <F9> :<C-u>call <SID>toggle_clean_copy_view()<CR>

" =================================================================
" 7. Emacs風スマート移動 & 便利キーバインド
" =================================================================
function! s:mwim_beginning_expr() abort
  let l:cur_col = col('.')
  let l:first_nonblank = match(getline('.'), '\S') + 1
  if l:first_nonblank == 0
    return '0'
  endif
  return l:cur_col == l:first_nonblank ? '0' : '^'
endfunction

function! s:mwim_beginning_i() abort
  let l:cur_col = col('.')
  let l:first_nonblank = match(getline('.'), '\S') + 1
  if l:first_nonblank == 0
    return "\<Home>"
  endif
  return l:cur_col == l:first_nonblank ? "\<Home>" : "\<C-o>^"
endfunction

function! s:mwim_end_expr() abort
  return (col('.') == col('$') - 1 && getline('.') =~# '\s$') ? 'g_' : '$'
endfunction

nnoremap <expr> 0     <SID>mwim_beginning_expr()
vnoremap <expr> 0     <SID>mwim_beginning_expr()
onoremap <expr> 0     <SID>mwim_beginning_expr()
nnoremap <expr> <C-a> <SID>mwim_beginning_expr()
vnoremap <expr> <C-a> <SID>mwim_beginning_expr()

nnoremap <expr> $     <SID>mwim_end_expr()
vnoremap <expr> $     <SID>mwim_end_expr()
onoremap <expr> $     <SID>mwim_end_expr()
nnoremap <expr> <C-e> <SID>mwim_end_expr()
vnoremap <expr> <C-e> <SID>mwim_end_expr()

inoremap <expr> <C-a> <SID>mwim_beginning_i()
inoremap <C-e> <End>
inoremap <C-f> <Right>
inoremap <C-b> <Left>
inoremap <C-h> <BS>
inoremap <C-d> <Del>
inoremap <C-k> <Del>
inoremap <M-h> <C-w>

cnoremap <C-a> <Home>
cnoremap <C-e> <End>
cnoremap <C-b> <Left>
cnoremap <C-f> <Right>
cnoremap <C-h> <BS>
cnoremap <C-d> <Del>
cnoremap <C-k> <Del>

inoremap <silent> <C-o> <End><CR>

nnoremap <C-c>m :sort u<CR>
vnoremap <C-c>m :sort u<CR>
nnoremap <C-c>a :sort<CR>
vnoremap <C-c>a :sort<CR>
nnoremap <C-x><Space> <C-v>
nnoremap <C-x>j :

nnoremap <silent> <C-c>w :NERDTreeToggle<CR>
nnoremap <silent> <C-c><C-w> :NERDTreeToggle<CR>
nnoremap <silent> <C-c>o :NERDTreeFocus<CR>
nnoremap <silent> <C-c><C-o> :NERDTreeFocus<CR>

nnoremap <silent> <C-j> :bprev<CR>
nnoremap <silent> <C-k> :bnext<CR>
nnoremap <silent> <C-l> :<C-u>nohlsearch<CR><C-l>
nnoremap j gj
nnoremap k gk
vnoremap < <gv
vnoremap > >gv

" =================================================================
" 8. RustRover風 Search Everywhere (クロスプラットフォーム対応)
" =================================================================
let g:fzf_layout = { 'window': { 'width': 0.85, 'height': 0.65 } }

let s:se_tabs = ['all', 'type', 'file', 'symbol', 'action', 'text']
let s:se_labels = {
\ 'all': 'すべて', 'type': '型', 'file': 'ファイル',
\ 'symbol': 'シンボル', 'action': 'アクション', 'text': 'テキスト'
\ }
let s:se_current_tab = 'file'

" Windows / Linux 共用の一時ファイルパス
let s:se_tmpfile = fnamemodify(tempname(), ':h') . '/vim_se_next'

function! s:se_header(active) abort
  let l:parts = []
  for l:t in s:se_tabs
    if l:t ==# a:active
      call add(l:parts, '【' . s:se_labels[l:t] . '】')
    else
      call add(l:parts, ' ' . s:se_labels[l:t] . ' ')
    endif
  endfor
  return join(l:parts, '') . '  (Ctrl-T:タブ切替)'
endfunction

function! s:search_everywhere_run(tab) abort
  let s:se_current_tab = a:tab
  let l:idx = index(s:se_tabs, a:tab)
  let l:next_tab = s:se_tabs[(l:idx + 1) % len(s:se_tabs)]
  let l:hdr = s:se_header(a:tab)

  let $FZF_DEFAULT_OPTS = '--header="' . l:hdr . '" --bind="ctrl-t:abort+execute-silent(echo ' . l:next_tab . ' > ' . s:se_tmpfile . ')"'
  call delete(s:se_tmpfile)

  if a:tab ==# 'all'
    Buffers
  elseif a:tab ==# 'file'
    Files
  elseif a:tab ==# 'text'
    Rg
  elseif a:tab ==# 'action'
    Commands
  elseif a:tab ==# 'symbol'
    if exists(':LspDocumentSymbol') && !empty(lsp#get_allowed_servers())
      LspDocumentSymbol
    else
      BTags
    endif
  elseif a:tab ==# 'type'
    if exists(':LspWorkspaceSymbol') && !empty(lsp#get_allowed_servers())
      LspWorkspaceSymbol
    else
      Tags
    endif
  endif
endfunction

augroup SearchEverywhereHook
  autocmd!
  autocmd FileType fzf tnoremap <buffer> <C-t> <C-t>
  autocmd BufLeave * if &ft ==# 'fzf' && filereadable(s:se_tmpfile) |
        \ let s:next = trim(get(readfile(s:se_tmpfile), 0, 'file')) |
        \ call delete(s:se_tmpfile) |
        \ call timer_start(10, {-> s:search_everywhere_run(s:next)}) |
        \ endif
augroup END

nnoremap <silent> <F2>         :<C-u>call <SID>search_everywhere_run(s:se_current_tab)<CR>
nnoremap <silent> <C-c><Space> :<C-u>call <SID>search_everywhere_run(s:se_current_tab)<CR>
nnoremap <silent> <C-p>        :<C-u>call <SID>search_everywhere_run('file')<CR>
nnoremap <silent> <C-g>        :<C-u>call <SID>search_everywhere_run('text')<CR>
nnoremap <silent> <C-x>b       :Buffers<CR>
nnoremap <silent> <C-x><C-r>   :History<CR>
nnoremap <silent> <C-c>s       :BLines<CR>
nnoremap <silent> <C-c>g       :Rg<CR>

" =================================================================
" 9. symbol-overlay 相当
" =================================================================
let s:overlay_matches = {}
let s:overlay_color_idx = 1

function! s:symbol_overlay_put() abort
  let l:word = expand('<cword>')
  if empty(l:word) | return | endif
  if has_key(s:overlay_matches, l:word)
    call matchdelete(s:overlay_matches[l:word])
    call remove(s:overlay_matches, l:word)
    echo 'Removed highlight: ' . l:word
  else
    let l:grp = 'SymbolOverlay' . s:overlay_color_idx
    let s:overlay_color_idx = (s:overlay_color_idx % 4) + 1
    let s:overlay_matches[l:word] = matchadd(l:grp, '\<' . escape(l:word, '\') . '\>')
    let @/ = '\<' . escape(l:word, '\') . '\>'
    echo 'Highlighted: ' . l:word . ' (M-n / M-p でジャンプ)'
  endif
endfunction

nnoremap <silent> <M-i> :<C-u>call <SID>symbol_overlay_put()<CR>
nnoremap <silent> <M-n> *zz
nnoremap <silent> <M-p> #zz

" =================================================================
" 10. 自動補完
" =================================================================
if has('patch-8.1.1880')
  set completeopt=menuone,noinsert,noselect,popup
  set completepopup=height:12,width:45,highlight:Pmenu,border:off
else
  set completeopt=menuone,noinsert,noselect
endif
set shortmess+=c
set pumheight=12

let g:asyncomplete_auto_popup = 1
let g:asyncomplete_min_chars = 1
let g:asyncomplete_popup_delay = 0
let g:lsp_text_edit_enabled = 1

augroup MyAsyncompleteSources
  autocmd!
  autocmd User asyncomplete_setup call asyncomplete#register_source(asyncomplete#sources#buffer#get_source_options({
      \ 'name': 'buffer', 'allowlist': ['*'], 'priority': 1,
      \ 'completor': function('asyncomplete#sources#buffer#completor'),
      \ }))
  autocmd User asyncomplete_setup call asyncomplete#register_source(asyncomplete#sources#file#get_source_options({
      \ 'name': 'file', 'allowlist': ['*'], 'priority': 10,
      \ 'completor': function('asyncomplete#sources#file#completor')
      \ }))
augroup END

let s:prescient_freq = {}
augroup PrescientTracker
  autocmd!
  autocmd CompleteDone * if !empty(v:completed_item) |
        \ let s:w = get(v:completed_item, 'word', '') |
        \ let s:prescient_freq[s:w] = get(s:prescient_freq, s:w, 0) + 1 |
        \ endif
augroup END

let s:kind_icons = {
\ 'function': '󰊕 fn', 'method': '󰊕 fn', 'variable': '󰀫 var',
\ 'field': '󰜢 fld', 'property': '󰜢 prop', 'class': '󰠱 cls',
\ 'struct': '󰙅 st', 'interface': ' if', 'module': '󰏗 mod',
\ 'constant': '󰏿 cst', 'keyword': '󰌋 kw', 'snippet': ' snp',
\ 'text': '󰉿 txt', 'file': '󰈙 file', 'folder': '󰉋 dir',
\ }

function! s:sort_rank(item, base) abort
  let l:word = get(a:item, 'word', '')
  let l:low_word = tolower(l:word)
  if l:word =~# '^_' | return 50 | endif
  if !empty(a:base) && stridx(l:low_word, a:base) == 0
    if l:word =~# '^[A-Z0-9_]\+$'
      return 20
    endif
    return 10
  endif
  if l:word =~# '^[A-Z0-9_]\+$' | return 40 | endif
  return 30
endfunction

function! s:compare_items(i1, i2) abort
  let l:r1 = get(a:i1, '_rank', 99)
  let l:r2 = get(a:i2, '_rank', 99)
  if l:r1 != l:r2 | return l:r1 - l:r2 | endif

  let l:s1 = get(a:i1, '_is_lsp', 0)
  let l:s2 = get(a:i2, '_is_lsp', 0)
  if l:s1 != l:s2 | return l:s2 - l:s1 | endif

  let l:f1 = get(s:prescient_freq, get(a:i1, 'word', ''), 0)
  let l:f2 = get(s:prescient_freq, get(a:i2, 'word', ''), 0)
  if l:f1 != l:f2 | return l:f2 - l:f1 | endif

  return strlen(get(a:i1, 'word', '')) - strlen(get(a:i2, 'word', ''))
endfunction

function! s:my_asyncomplete_preprocessor(options, matches) abort
  let l:items = []
  let l:seen = {}
  let l:base = tolower(a:options['base'])
  let l:tokens = split(l:base, '\s\+')

  let l:source_names = sort(keys(a:matches), {a, b -> (b =~# 'lsp') - (a =~# 'lsp')})

  for l:source_name in l:source_names
    let l:match_info = a:matches[l:source_name]
    let l:is_lsp = (l:source_name =~# 'lsp') ? 1 : 0

    for l:item in l:match_info['items']
      let l:word = get(l:item, 'word', '')
      let l:low_word = tolower(l:word)

      let l:matched = 1
      for l:tok in l:tokens
        if stridx(l:low_word, l:tok) < 0 | let l:matched = 0 | break | endif
      endfor
      if !l:matched | continue | endif

      if has_key(l:seen, l:word) | continue | endif
      let l:seen[l:word] = 1

      let l:abbr = get(l:item, 'abbr', l:word)
      if l:abbr =~# '^[^(]\+(.+)$' && strlen(l:abbr) > 22
        let l:item['abbr'] = substitute(l:abbr, '(\zs.*\ze)$', '…', '')
      endif

      let l:kind = tolower(trim(get(l:item, 'menu', '')))
      if has_key(s:kind_icons, l:kind)
        let l:item['menu'] = s:kind_icons[l:kind]
      elseif l:source_name ==# 'buffer'
        let l:item['menu'] = '[buf]'
      endif

      let l:item['_rank'] = s:sort_rank(l:item, l:base)
      let l:item['_is_lsp'] = l:is_lsp
      call add(l:items, l:item)
    endfor
  endfor

  call sort(l:items, function('s:compare_items'))
  call asyncomplete#preprocess_complete(a:options, l:items)
endfunction

let g:asyncomplete_preprocessor = [function('s:my_asyncomplete_preprocessor')]

function! s:on_tab() abort
  if pumvisible()
    return complete_info(['selected']).selected == -1 ? "\<C-n>\<C-y>" : "\<C-y>"
  elseif vsnip#available(1)
    return "\<Plug>(vsnip-expand-or-jump)"
  else
    return "\<Tab>"
  endif
endfunction

function! s:on_s_tab() abort
  if pumvisible()
    return "\<C-p>"
  elseif vsnip#jumpable(-1)
    return "\<Plug>(vsnip-jump-prev)"
  else
    return "\<C-h>"
  endif
endfunction

inoremap <silent><expr> <Tab>   <SID>on_tab()
snoremap <silent><expr> <Tab>   vsnip#jumpable(1)  ? "\<Plug>(vsnip-jump-next)" : "\<Tab>"
inoremap <silent><expr> <S-Tab> <SID>on_s_tab()
snoremap <silent><expr> <S-Tab> vsnip#jumpable(-1) ? "\<Plug>(vsnip-jump-prev)" : "\<S-Tab>"
inoremap <silent><expr> <CR>    pumvisible() ? (complete_info(['selected']).selected != -1 ? "\<C-y>" : "\<C-e>\<CR>") : lexima#expand('<LT>CR>', 'i')
inoremap <silent><expr> <C-n>   pumvisible() ? "\<Down>" : "\<C-n>"
inoremap <silent><expr> <C-p>   pumvisible() ? "\<Up>" : "\<C-p>"

" =================================================================
" 11. LSP & スマートジャンプ
" =================================================================
let g:NERDTreeDirArrowExpandable = '▸'
let g:NERDTreeDirArrowCollapsible = '▾'
let g:NERDTreeRespectWildIgnore = 1
let g:NERDTreeShowHidden = 1
let g:NERDTreeWinSize = 30

let g:rustfmt_autosave = 1

let g:lsp_diagnostics_enabled = 1
let g:lsp_diagnostics_echo_cursor = 1
let g:lsp_diagnostics_echo_delay = 100
let g:lsp_diagnostics_float_cursor = 0
let g:lsp_diagnostics_virtual_text_enabled = 0
let g:lsp_signs_enabled = 1
let g:lsp_highlights_enabled = 1
let g:lsp_inlay_hints_enabled = 1
let g:lsp_signs_error = {'text': '✖'}
let g:lsp_signs_warning = {'text': '⚠'}
let g:lsp_signs_information = {'text': 'ℹ'}
let g:lsp_signs_hint = {'text': 'ℹ'}

let g:lsp_signature_help_enabled = 0
let g:lsp_preview_float = 1
let g:lsp_preview_keep_focus = 0
let g:lsp_float_max_width = 50
let g:lsp_float_max_height = 14

let g:lsp_settings = {
\   'rust-analyzer': {
\     'workspace_config': {
\       'rust-analyzer': {
\         'checkOnSave': {'command': 'clippy'},
\         'completion': {'autoimport': {'enable': v:true}},
\       }
\     }
\   }
\ }

if executable('pyright-langserver')
  au User lsp_setup call lsp#register_server({
    \ 'name': 'pyright-langserver',
    \ 'cmd': {server_info->['pyright-langserver', '--stdio']},
    \ 'allowlist': ['python'],
    \ 'workspace_config': {'python': {'analysis': {'autoSearchPaths': v:true, 'useLibraryCodeForTypes': v:true, 'diagnosticMode': 'openFilesOnly'}}}
    \ })
elseif executable('pylsp')
  au User lsp_setup call lsp#register_server({
    \ 'name': 'pylsp', 'cmd': {server_info->['pylsp']}, 'allowlist': ['python'],
    \ })
endif

if executable('rust-analyzer')
  au User lsp_setup call lsp#register_server({
    \ 'name': 'rust-analyzer', 'cmd': {server_info->['rust-analyzer']}, 'allowlist': ['rust'],
    \ })
endif

if executable('clangd')
  au User lsp_setup call lsp#register_server({
    \ 'name': 'clangd', 'cmd': {server_info->['clangd', '--background-index', '--clang-tidy']},
    \ 'allowlist': ['c', 'cpp', 'objc', 'objcpp'],
    \ })
endif

function! s:smart_jump_fallback() abort
  let l:orig_buf = bufnr('%')
  let l:orig_pos = getpos('.')
  let l:file = findfile(expand('<cfile>'))
  if !empty(l:file) && filereadable(l:file)
    execute 'edit ' . fnameescape(l:file)
    return
  endif
  try
    execute "normal! g\<C-]>"
  catch
    try
      execute "normal! [\<C-i>"
    catch
      normal! gd
    endtry
  endtry
  if bufnr('%') == l:orig_buf && getpos('.') == l:orig_pos
    let l:word = expand('<cword>')
    if !empty(l:word)
      silent! execute 'vimgrep /\<' . escape(l:word, '/\') . '\>/j %'
      copen
    endif
  endif
endfunction

function! s:lsp_smart_xref_dwim() abort
  let l:servers = filter(lsp#get_allowed_servers(), 'lsp#capabilities#has_definition_provider(v:val)')
  if empty(l:servers)
    call s:smart_jump_fallback()
    return
  endif
  let l:cur_uri = lsp#utils#get_buffer_uri()
  let l:cur_line = line('.') - 1
  call lsp#send_request(l:servers[0], {
  \ 'method': 'textDocument/definition',
  \ 'params': {'textDocument': lsp#get_text_document_identifier(), 'position': lsp#get_position()},
  \ 'on_notification': function('s:handle_dwim_response', [l:cur_uri, l:cur_line]),
  \ })
endfunction

function! s:handle_dwim_response(cur_uri, cur_line, data) abort
  if lsp#client#is_error(a:data['response']) || !has_key(a:data['response'], 'result') || empty(a:data['response']['result'])
    LspReferences
    return
  endif
  let l:res = a:data['response']['result']
  let l:loc = type(l:res) == v:t_list ? l:res[0] : l:res
  let l:target_uri = get(l:loc, 'uri', get(l:loc, 'targetUri', ''))
  let l:range = get(l:loc, 'range', get(l:loc, 'targetSelectionRange', {}))
  let l:target_line = get(get(l:range, 'start', {}), 'line', -1)

  if tolower(l:target_uri) ==# tolower(a:cur_uri) && l:target_line == a:cur_line
    echo '★すでに定義元です → 参照一覧 (References) を表示します'
    LspReferences
  else
    LspDefinition
  endif
endfunction

function! s:lsp_toggle_help() abort
  for l:w in range(1, winnr('$'))
    if getwinvar(l:w, '&previewwindow') || bufname(winbufnr(l:w)) =~# 'lsp'
      pclose
      return
    endif
  endfor
  LspHover
endfunction

function! s:configure_lsp() abort
  setlocal omnifunc=lsp#complete
  nnoremap <buffer> <silent> <C-]> :<C-u>call <SID>lsp_smart_xref_dwim()<CR>
  nnoremap <buffer> <silent> <M-.> :<C-u>call <SID>lsp_smart_xref_dwim()<CR>
  inoremap <buffer> <silent> <M-.> <Esc>:<C-u>call <SID>lsp_smart_xref_dwim()<CR>
  nnoremap <buffer> gd :<C-u>LspDefinition<CR>
  nnoremap <buffer> gD :<C-u>LspReferences<CR>
  nnoremap <buffer> <C-c>f :<C-u>LspReferences<CR>
  nnoremap <buffer> <silent> <C-q> :<C-u>call <SID>lsp_toggle_help()<CR>
  nnoremap <buffer> <C-c>d :<C-u>LspHover<CR>
  nnoremap <buffer> K :<C-u>LspHover<CR>
  nnoremap <buffer> <C-c>r :<C-u>LspRename<CR>
  nnoremap <buffer> <C-c><C-a> :<C-u>LspCodeAction<CR>
  nnoremap <buffer> <C-c>i :<C-u>LspInlayHintsToggle<CR>
  nnoremap <buffer> <F8> :<C-u>LspNextDiagnostic<CR>
  nnoremap <buffer> <S-F8> :<C-u>LspPreviousDiagnostic<CR>
  nnoremap <buffer> [g :<C-u>LspPreviousDiagnostic<CR>
  nnoremap <buffer> ]g :<C-u>LspNextDiagnostic<CR>
  nnoremap <buffer> <C-c>e :<C-u>LspDocumentDiagnostics<CR>
  nnoremap <buffer> gs :<C-u>LspDocumentSymbol<CR>
  nnoremap <buffer> gS :<C-u>LspWorkspaceSymbol<CR>
  nnoremap <buffer> gQ :<C-u>LspDocumentFormat<CR>
  vnoremap <buffer> gQ :LspDocumentRangeFormat<CR>
endfunction

augroup MyLsp
  autocmd!
  autocmd User lsp_buffer_enabled call s:configure_lsp()
augroup END

nnoremap <silent> <C-]> :<C-u>call <SID>smart_jump_fallback()<CR>
nnoremap <silent> <M-.> :<C-u>call <SID>smart_jump_fallback()<CR>

" =================================================================
" 12. 自動処理 & Quickfix・辞書ウィンドウ対応 (Windowsのドライブレター対応)
" =================================================================
augroup MyVimrc
  autocmd!
  autocmd BufWritePost *vimrc source $MYVIMRC
  autocmd QuickfixCmdPost vimgrep,grep copen
  autocmd FileType qf,help,ref-*,lsp-hover nnoremap <buffer> <silent> q :<C-u>close<CR>
  autocmd BufEnter ==Translate==\ Excite nnoremap <buffer> <silent> q :<C-u>close<CR>

  autocmd BufReadPost *
    \ if line("'\"") > 0 && line("'\"") <= line("$") |
    \   exe "normal! g`\"" |
    \ endif

  autocmd BufWritePre * if &ft !=# 'markdown' | :%s/\s\+$//e | endif
  autocmd BufWritePre *.rs,*.dart silent! LspDocumentFormatSync
augroup END

augroup MyXML
  autocmd!
  autocmd FileType xml,html inoremap <buffer> </ </<C-x><C-o>
augroup END

let g:ref_source_webdict_sites = {
\   'je': { 'url': 'https://ejje.weblio.jp/content/%s' },
\   'ej': { 'url': '%s' },
\ }
let g:ref_source_webdict_sites.default = 'ej'
function! g:ref_source_webdict_sites.je.filter(output)
  return join(split(a:output, "\n")[15 :], "\n")
endfunction
function! g:ref_source_webdict_sites.ej.filter(output)
  return join(split(a:output, "\n")[15 :], "\n")
endfunction

function! s:qf_to_fzf() abort
  let l:qf = getqflist()
  if empty(l:qf) | return | endif
  cclose
  let l:lines = map(l:qf, 'bufname(v:val.bufnr) . ":" . v:val.lnum . ":" . v:val.col . ": " . trim(v:val.text)')
  call fzf#run(fzf#wrap({
  \ 'source': l:lines,
  \ 'sink': function('s:qf_fzf_sink'),
  \ 'options': ['--prompt', 'LSP (fzf)> ', '--delimiter', ':', '--preview-window', 'none']
  \ }))
endfunction

function! s:qf_fzf_sink(line) abort
  " Windowsのドライブレター（C:\ 等）が含まれていても正しくパスを抽出
  let l:m = matchlist(a:line, '^\(.\{-}\):\(\d\+\):\(\d\+\):')
  if !empty(l:m)
    execute 'edit ' . fnameescape(l:m[1])
    call cursor(str2nr(l:m[2]), str2nr(l:m[3]))
    normal! zz
  endif
endfunction

augroup LspQfToFzf
  autocmd!
  autocmd QuickFixCmdPost Lsp* call timer_start(10, {-> s:qf_to_fzf()})
augroup END

nnoremap <silent> <C-Up>    :resize +2<CR>
nnoremap <silent> <C-Down>  :resize -2<CR>
nnoremap <silent> <C-Right> :vertical resize +2<CR>
nnoremap <silent> <C-Left>  :vertical resize -2<CR>
