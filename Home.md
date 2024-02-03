# 前言
此系列文章內容除了基本觀念介紹與實際案例分享外，於每個小章節最後保留一些問題或實作項目，提供閱讀此教學系列的學習者在學習之餘能夠進行反思與練習，能夠靈活運用教學中傳達的知識
# 系列簡介
* 此系列的前半段著重於Vue3的介紹與開發，並逐步加入開發時常用的套件與UI框架，最終完成一個完整的前端項目
* 此系列的中段著重於後端的介紹與開發，簡單介紹.NET Framework與.NET Core的差異性，並使用.NET 8為例，逐步打造出一個完整的後端項目
* 此系列的後半段著重於資料庫的介紹，並以MSSQL為例，引導使用者完成資料庫的規劃與建立
# 誰適合閱讀這個系列
* 具備 HTML / CSS / Javascript 基礎，想學習Vue框架的人員
* 前端工程師(Front-end Engineer)想轉戰全端工程師(Full-Stack Engineer)的人員
* 後端工程師(Back-end Engineer)想轉戰全端工程師(Full-Stack Engineer)的人員
* 對於資料庫沒有概念想從頭學習的人員
* 未學習過任何強型態語言的人員
# 開始前的準備
### Node.js
Node.js 是一個開放原始碼、跨平台以V8 為核心的JavaScript程式實際執行環境，專注於伺服器端和網路應用系統；NPM為Node.js的套件管理工具，提供使用者可透過指令下載別人開發好的套件並運用於程式碼中

下載路徑：[官方下載點](https://nodejs.org/en/download/)
### Visual Studio Code
Visual Studio Code是一款由微軟開發且跨平台的免費原始碼編輯器。該軟體以擴充元件的方式支援語法突顯、程式碼自動補全、程式碼重構功能，通常用來作為前端項目的開發工具。

下載路徑：[官方下載點](https://code.visualstudio.com/download)
### Visual Studio 2022
Visual Studio是一款由微軟開發的程式編輯器，通常使用免費的Community版本，通常用來作為後端項目的開發工具，本系列專案範例以.NET 8為主，因此需使用2022版本；Nuget為Visual Studio提供的套件管理工具，可使用命令列或圖形化介面進行套件的下載

下載路徑：[官方下載點](https://visualstudio.microsoft.com/zh-hant/vs/community/)
