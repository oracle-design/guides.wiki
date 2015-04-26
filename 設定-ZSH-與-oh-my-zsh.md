* 安裝 zsh

````
$ brew install zsh
````

* 允許系統使用透過 brew 安裝的 zsh

```sh
$ vim /etc/shells

# 在最後一行加入 "/usr/local/bin/zsh"
# 然後存檔離開
```

* 安裝 [oh-my-zsh](https://github.com/robbyrussell/oh-my-zsh)

````
$ curl -L http://install.ohmyz.sh | sh
````

