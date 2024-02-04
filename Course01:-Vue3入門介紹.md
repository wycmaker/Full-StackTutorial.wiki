# Outline
* 認識新的建構工具—Vite
* Vue CLI介紹
* 比較Vue CLI與Vite的差異
* 比較Vue2與Vue3的差異
* Composition API與Option API
* 未來開發模式—Composition API + setup語法糖
# 內文
## 認識新的建構工具—Vite
Vite是一種新型態的前端建構工具，與Webpack扮演相同的角色，能夠顯著提升前端開發體驗，主要由兩個部分組成：
* 一個開發伺服器，代碼基於原生的[ESM](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules)模式，藉助於[esbuild](https://esbuild.github.io/)的幫助，將專案中的套件依賴進行預建構，讓啟動開發伺服器的速度快到驚人，並透過模塊抽換的方式進行熱更新，解決專案項目過大修改程式碼時，熱更新的等待時間
* 一套建構指令，透過[Rollup](https://rollupjs.org/)來打包專案的所有程式碼，可搭配其Plugin來配置發佈的相關細節，Vite也提供自己的插件配置，可以讓使用者靈活配置發佈的選項

--專案建立過程

## Vue CLI介紹
[Vue CLI](https://cli.vuejs.org/zh/)為基於Vue.js進行快速開發的完整系統，提供基本的專案配置項，讓使用者可以透過命令列快速的建立自己的專案項目，Vue CLI的開發伺服器與專案打包都是由[webpack](https://webpack.js.org/)負責，同時可以創建Vue2與Vue3的專案，有豐富的開發社群與插件可供使用，由於Vue.js團隊提出新的建構工具Vite，因此已進入維護模式。

--專案建立過程

## Vue CLI與Vite的差異

|      |  Vue CLI   | Vite  |
|  :----:  |  :----:  | :----:  |
| 開發伺服器  | webpack  | esbuild + vite |
| 打包工具  | webpack  | rollup |
| 建構速度  | 慢  | 快 |
| 開發社群支持  | 多  | 少 |
| 插件(Plugin)支援  | 多  | 少 |
| Vue版本  | Vue2 + Vue3  | Vue2(需額外安裝[插件](https://www.npmjs.com/package/@vitejs/plugin-vue2)) + Vue3 |
| 未來發展性  | 低  | 高 |

--建構過程圖

## Vue2與Vue3的差異
## Composition API與Option API
## Composition API + <script setup>
# 課後練習
1. 以Vite建立一個基於Vue3的前端專案
2. 用Option API、Composition API、<script setup>分別建立一個組件
# 參考資訊
* Vite官網：[https://cn.vitejs.dev/guide/](https://cn.vitejs.dev/guide/)
* Vue CLI官網：[https://cli.vuejs.org/zh/](https://cli.vuejs.org/zh/)
* Vue官網：[https://vuejs.org/](https://vuejs.org/)