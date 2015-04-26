* 安裝 zsh

````
$ brew install zsh
````

* 允許系統使用透過 brew 安裝的 zsh

```sh
$ vim /etc/shells

# 在最後一行加入 "/usr/local/bin/zsh"
```

* 安裝 [oh-my-zsh](https://github.com/robbyrussell/oh-my-zsh)

````
$ curl -L http://install.ohmyz.sh | sh
````

----

Oh my zsh 的相關設定可參考官網，在 `~/.zshrc` 中也已經有很多範例可參考。必須注意的是若原本使用 bash 時新增到 .bash_profile 過的設定，必須轉移到 .zshrc 檔案中。

推薦開啟 bundler 外掛，寫 Rails 時就可以不用每次執行指令都打 bundler exec，會自動幫忙補上。

[Zsh syntax highlighting] 也推薦使用，比較不容易打錯指令。