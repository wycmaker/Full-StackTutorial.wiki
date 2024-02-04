# Outline
* Git介紹與使用教學
* 系統基本概念介紹
# Git介紹與使用教學
### Git
一個分散式的版本控制的軟體，除了個人開發使用可以做為修改的歷程紀錄外，最常用在多人共同開發的環境，透過`git add`、`git commit`、`git push`與`git pull`指令來完成程式碼的同步；並提供分支功能讓開發者可以區分不同開發階段的程式碼，像是穩定版、開發版、測試版本，可藉由`git checkout`與`git merge`來處理分支的切換與合併。

* `git add`：作用為將修改的檔案加入至待commit的清單，指令為`git add <fileName>`，若想要一次加入全部檔案可以使用`git add -A`指令

* `git commit`：作用為將修改內容進行提交，指令為`git commit -m <message>`，進行commit後本地端就會多一筆提交紀錄，後續須經由`git push`指令將提交上傳至git伺服器

* `git push`：作用為將暫存於本地端的commit上傳至git伺服器，指令為`git push origin/<分支名稱>`，上傳成功後其他共同開發者就可透過`git pull`指令同步最新的程式碼版本

* `git pull`：作用為將git伺服器尚未同步至本地端的commit抓取至本地端，指令為`git pull`，預設會是抓取與本地端分支相同名稱的分支

在git的Repository中通常會有一個檔案`.gitignore`，它的功用為過濾掉無需上傳至git伺服器的資料夾或檔案，像前端項目的`node_modules`、後端項目的`packages`等專案套件實際的安裝檔，或是本地端產生的log檔案等。

```txt

// 忽略單一資料夾
node_modules

// 忽略單一檔案
packages/print/readme.md

// 忽略特定附檔名
*.txt

```
### SourceTree
是一個提供GUI介面供使用者管理版本控制(git)的軟體，透過圖形化的介面將git的指令轉化為系統功能按鈕，讓使用者僅需基礎的git知識，即可輕鬆地完成版本控制的工作

下載路徑：[官方下載點](https://www.sourcetreeapp.com/)

### SourceTree使用教學


![圖片1](https://github.com/wycmaker/Full-StackTutorial/assets/55441312/48d3777f-7adb-4109-9886-65bca3f4bc9b)
![圖片2](https://github.com/wycmaker/Full-StackTutorial/assets/55441312/0359adcb-432e-40b4-8ea1-4a2938065f5b)

# 系統基本概念介紹