### Ruby入力補完辞書です。

ファイル(ruby_method_complete)を読ませて入力補完の単語数を増やします。

>(例 dein ~/.vim)

vim8 + neocomplete

.vimrc

```vimL

call dein#add('takkii/dict')

let g:neocomplete#force_omni_input_patterns.ruby = '[^. *\t]\.\w*\|\h\w*::'
let g:neocomplete#sources#dictionary#dictionaries = {
 \   'ruby': $HOME . '/.vim/repos/github.com/takkii/dict/load/ruby/standard/ruby_method_neocomplete',
 \ }

```

>(例 dein ~/.config/nvim)

neovim + deoplete

init.vim

```vimL

call dein#add('takkii/dict')

setlocal dictionary+=~/.config/nvim/repos/github.com/takkii/dict/load/ruby/standard/ruby_method_deoplete
call deoplete#custom#source(
 \ 'dictionary', 'ruby', ['[^. *\t]\.\w*\|\h\w*::'])

```

### tanrakuは統合されました。

```markdown
# zinbeijettプロジェクト内にtanrakuがあります。

require 'tanraku'
```

※ tanrakuとtanraku_logが補完リストにあります。

neovim/ruby_method.txt

> 秀丸、EmEditor、NeovimなどWindowsテキストエディタで入力補完辞書として指定できます。

Vimを起動して、インストールまたは更新します。

>:call dein#install()

>:call dein#update()

neocomplete + deopleteでは[D]と表示されます。

※ deopleteは末尾の()内も表示されます。変更または削除してお使いください。

サンプルをどうぞ。

「入力補完画像」

Vim8 + neocomplete

![ネオコンで辞書候補](https://github.com/takkii/dict/blob/main/images/image.gif)

「入力補完動画」

Vim8 + neocomplete

![ネオコンで辞書候補](https://github.com/takkii/dict/blob/main/images/movie.gif)

neovim + deoplete

![deopleteで辞書候補](https://github.com/takkii/dict/blob/main/images/movie_deo.gif)

Emacs + auto-complete

> git clone https://github.com/takkii/dict.git

```lisp
(require 'auto-complete-config)
;; PATH : dict フォルダ設置場所指定
(add-to-list 'ac-dictionary-directories "~/dict/load/ruby/emacs/")
(ac-config-default)
(setq ac-use-menu-map t)
```

![auto-completeで入力補完辞書](https://github.com/takkii/dict/blob/main/images/auto-complete.gif)

[ company-dict ]

```lisp
(require 'company-dict)
;; Where to look for dictionary files. Default is ~/.emacs.d/dict
(setq company-dict-dir (concat user-emacs-directory "dict/load/ruby/emacs/"))
;; Optional: if you want it available everywhere
(add-to-list 'company-backends 'company-dict)

;; Optional: evil-mode users may prefer binding this to C-x C-k for vim
;; omni-completion-like dictionary completion
(define-key evil-insert-state-map (kbd "C-x C-k") 'company-dict)
```

[ 設置 ]

```markdown
mkdir ~/.emacs.d/dict
cd ~/.emacs.d/dict
git clone https://github.com/takkii/dict.git
```

[ install ]

```markdown
emacs
package-install company-dict
```

#### notepadpp-rubyより移動、プロジェクトは削除しました。

![NotePad++](https://github.com/takkii/dict/blob/main/images/result.gif)

```markdown
# ruby.xmlの移動先
C:\Program Files\Notepad++\autoCompletion\ruby.xml

# dictプロジェクト内notepadppに移動
cd dict/load/ruby/notepadpp

# 管理者権限で実行
cp ruby.xml "C:/Program Files/Notepad++/autoCompletion"

# sudoコマンドで実行
sudo cp ruby.xml "C:/Program Files/Notepad++/autoCompletion"
```

- PHP, Javascript、elixirはプラグイン側で繋いであります。

※ フォルダ構成をみてPATHをつなげば、テキストエディタで補完リストにできます。

- 補完リスト表示するときのデータ加工は各自で行ってください。

> 作者 Takayuki Kamiyama
