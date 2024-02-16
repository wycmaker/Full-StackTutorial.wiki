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

> 專案建立
```powsershell
npm create vite@latest
```

> 選擇開發語言(Vue)

![1707923062939](https://github.com/wycmaker/Full-StackTutorial/assets/55441312/f0db16c2-49e7-40b8-b05c-b3a4f7c11870)

> 選擇專案配置項目(選擇Customize)

![1707923087177](https://github.com/wycmaker/Full-StackTutorial/assets/55441312/0582e115-30a9-4b87-b264-015cec4adb71)

> 設定專案配置項

![1707923150062](https://github.com/wycmaker/Full-StackTutorial/assets/55441312/c51e1aa8-5b8c-4371-b3a6-8044f3c00d53)

> 專案運行畫面

![1707923378595](https://github.com/wycmaker/Full-StackTutorial/assets/55441312/aff2c84a-0246-46c9-86d9-629963876bde)

## Vue CLI介紹
[Vue CLI](https://cli.vuejs.org/zh/)為基於Vue.js進行快速開發的完整系統，提供基本的專案配置項，讓使用者可以透過命令列快速的建立自己的專案項目，Vue CLI的開發伺服器與專案打包都是由[webpack](https://webpack.js.org/)負責，同時可以創建Vue2與Vue3的專案，有豐富的開發社群與插件可供使用，由於Vue.js團隊提出新的建構工具Vite，因此已進入維護模式。

> 安裝
```powsershell
npm install -g @vue/cli
```
> 專案建立
```powsershell
vue create vue-cli
```
> 選擇範本或自訂選項

![1707922353374](https://github.com/wycmaker/Full-StackTutorial/assets/55441312/f16f77c0-26a1-44bf-bdb3-aeb98f880315)

> 選擇專案所需的功能

![1707922389759](https://github.com/wycmaker/Full-StackTutorial/assets/55441312/4ee6714c-207f-4eab-9f91-48fa61c5e0fb)

> 選擇Vue版本(以vue3為主)

![1707922409729](https://github.com/wycmaker/Full-StackTutorial/assets/55441312/6c296091-12a6-4d90-89c3-4f635aca2105)

> 選擇是否使用HTML5的History API(選擇No使用Hash模式)

![1707922426147](https://github.com/wycmaker/Full-StackTutorial/assets/55441312/54c7a083-fa79-4cce-a5e4-956a37ba7c8b)

> 選擇CSS預處理器(選擇Sass/SCSS)

![1707922439966](https://github.com/wycmaker/Full-StackTutorial/assets/55441312/68d17d58-729d-4abb-b6a2-fa0dbc1e875c)

> 選擇設定檔放置位置(選package.json)

![1707922454425](https://github.com/wycmaker/Full-StackTutorial/assets/55441312/9ecffdbf-7bc9-4abb-8ef5-0e08cf8900c6)

> 是否儲存為常用範本(先選擇No)

![1707922469800](https://github.com/wycmaker/Full-StackTutorial/assets/55441312/9c275e85-af88-4501-a4fc-41adb3202d3f)

> 完成專案建立

![1707922815215](https://github.com/wycmaker/Full-StackTutorial/assets/55441312/821ae2d6-4b24-41c4-a8fc-cae207ae7d23)

> 專案運行畫面

![1707922895210](https://github.com/wycmaker/Full-StackTutorial/assets/55441312/f7aeadbd-36f0-45ef-a4b9-6b8d6c2a4316)


## Vue CLI與Vite的差異

> Vue CLI建構專案流程圖

![YnLilCd](https://github.com/wycmaker/Full-StackTutorial/assets/55441312/2ac17074-5db9-47e2-b98b-c7296089ed8c)

> Vite建構專案流程圖

![KJdAe77](https://github.com/wycmaker/Full-StackTutorial/assets/55441312/6c43e763-0d32-487f-ac30-48c70b55094f)

|      |  Vue CLI   | Vite  |
|  :----:  |  :----:  | :----:  |
| 開發伺服器  | webpack  | esbuild + vite |
| 打包工具  | webpack  | rollup |
| 建構速度  | 慢  | 快 |
| 開發社群支持  | 多  | 少 |
| 插件(Plugin)支援  | 多  | 少 |
| Vue版本  | Vue2 + Vue3  | Vue2(需額外安裝[插件](https://www.npmjs.com/package/@vitejs/plugin-vue2)) + Vue3 |
| 未來發展性  | 低  | 高 |

## Vue2與Vue3的差異

> 生命週期變化

|  Vue 2   | Vue3  |
|  :----:  | :----:  |
|  ![lifecycle](https://github.com/wycmaker/Full-StackTutorial/assets/55441312/10a9f408-5a78-401c-88ac-b8a876cc5e3c) | ![lifecycle DLmSwRQE](https://github.com/wycmaker/Full-StackTutorial/assets/55441312/dda7045e-1f61-4432-8eb3-104de1179807) |

> 瀏覽器兼容性

* Vue2：雙向繫結的核心為[Object.defineProperty()](https://developer.mozilla.org/zh-TW/docs/Web/JavaScript/Reference/Global_Objects/Object/defineProperty)，因為元件每次渲染都是將data裡的資料通過defineProperty雙向繫結上，之前沒有後加的屬性是不會被繫結上，也就不會觸發更新渲染，因此在vue2無法實現對陣列物件的深層監聽；可兼容IE瀏覽器，ES6以上的語法可以透過[Babel](https://babeljs.io/)進行兼容性的處理。

* Vue3：雙向繫結的核心為[Proxy](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Proxy)，Proxy需要的是整體，不需要關心裡面有什麼屬性，而且Proxy的配置項有13種，可以做更細緻的事情，因此在Vue3可以實現對物件或陣列的深層監聽；由於Vue3底層採用Proxy，且Proxy不相容於IE，因此Vue3直接放棄對IE的支持。

> Option API 與 Composition API開發

* Vue2：僅能使用`Option API`進行開發

* Vue3：可同時使用`Option API`與`Composition API`進行開發，但官方推薦使用`Composition API`

> 共用方法撰寫方式

* Vue2：採用[mixins](https://v2.cn.vuejs.org/v2/guide/mixins.html)可將多個組件共用的變數與方法獨立出來寫成Mixins，後續在使用到的組件中做引入的動作

* Vue3：採用[Composables](https://vuejs.org/guide/reusability/composables)可將多個組件共用的變數與方法獨立出來寫成Composables，後續在使用到的組件中做引入的動作

## Composition API與Option API

* Option API：使用程式的性質將整體邏輯區分為不同區塊，例如：`data`、`mounted`、`methods`、`computed`、`watch`等等，若組件複雜度高的話，維護時容易發生需要一直上下查找對應的data與使用到的method，不利於後續維護

* Composition API：可使用功能的邏輯將整體程式區分為不同區塊，例如：區塊A為查詢資料，則將查詢條件用的的變數、函式寫在一起；區塊B為修改頁面資料，則可將修改會用到的變數與資料放在一起，由於是以整體功能做程式的切分，可以將一個完整頁面的邏輯切分為多個不同的區塊，並提取出共用的功能區塊進行複用；在維護上因整體邏輯用到的變數與函式寫在一塊，因此會較容易進行維護。

* [setup語法糖](https://vuejs.org/api/sfc-script-setup.html)：由於使用`Composition API`會將變數與函式都寫在`setup`函式中，在透過return將變數與函數綁定至`template`上做使用，當頁面的變數與函式過多時，容易發生忘記return的情形，因此vue3提供的`setup`語法糖；`setup語法糖的使用方式為在`script`標籤加上`setup`的tag，在此區塊內可以直接進行變數的宣告與函式的定義，無須進行return即可在`template`標籤內使用變數與函式，因此程式碼會較為簡潔

> 概念圖

![1652174208](https://github.com/wycmaker/Full-StackTutorial/assets/55441312/2a8a5e7f-c3c1-45c8-a335-3ae02a834b46)

> 實際程式撰寫範例

![1707926355912](https://github.com/wycmaker/Full-StackTutorial/assets/55441312/3c56ac70-50e2-4485-8393-9ad76c108c56)

# 課後練習
1. 以Vite建立一個基於Vue3的前端專案
2. 用Option API、Composition API、<script setup>分別建立一個組件
# 參考資訊
* Vite官網：[https://cn.vitejs.dev/guide/](https://cn.vitejs.dev/guide/)
* Vue CLI官網：[https://cli.vuejs.org/zh/](https://cli.vuejs.org/zh/)
* Vue官網：[https://vuejs.org/](https://vuejs.org/)