* 安裝 zsh

````
$ brew install zsh
````

* 允許系統使用透過 brew 安裝的 zsh

```sh
$ sudo vim /etc/shells

# 在最後一行加入 "/usr/local/bin/zsh"
```

* 安裝 [oh-my-zsh](https://github.com/robbyrussell/oh-my-zsh)

````
$ curl -L http://install.ohmyz.sh | sh
````

----

zsh + oh-my-zsh 這套 framework，為終端機的操作提供了更多的可能性，可以更容易地去拼湊出自己想要的功能。Oh my zsh 的相關設定可參考官網，在 `~/.zshrc` 中也已經有很多範例可參考。必須注意的是若原本使用 bash 時新增到 .bash_profile 過的設定，必須轉移到 .zshrc 檔案中。

Oh my zsh 提供很多 [Theme](http://zshthem.es/) 可以選擇，也可以自行客製化，在 .zshrc 的 `ZSH_THEME` 變數欄位可以指定想要使用的 Theme。

另外推薦開啟 bundler 外掛，寫 Rails 時就可以不用每次執行指令都打 bundler exec，會自動幫忙補上。