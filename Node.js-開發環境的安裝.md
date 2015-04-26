假設 Rails 的開發環境已經安裝完成了，或者至少已經安裝好 Homebrew，才開始下面的步驟。

## 使用 NVM 來管理 node.js 的版本

先安裝 nvm

```sh
$ git clone git://github.com/creationix/nvm.git ~/.nvm
```

然後把下面這兩行加到 .bash_profile 中（若使用 zsh 則是加到 .zshrc）

```sh
export NVM_DIR="/Users/<userName>/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh"  # This loads nvm
```

## 安裝穩定版的 node.js

```sh
# 安裝 node.js，這邊需要一點時間
$ nvm install -s stable

# 將剛安裝的 node.js 指定為預設版本
$ nvm alias default stable
```

## 安裝 bower

因為常需要使用 bower 來管理前端套件，所以直接將 bower 安裝到電腦裡

```sh
$ npm install -g bower
```

---

到這邊 node.js 的環境大概就準備完成了。