# Outline
* 模板語法介紹
* Directive介紹
* 響應式數據(ref、reactive)介紹
* 計算屬性(Computed)介紹
* 事件綁定、修飾符(Modifiers)介紹
* 監聽器(Wacth、WatchEffect)介紹
* 生命週期介紹
# 內文

## 模板語法介紹

Vue使用一種基於HTML的模板語法，讓在組件中聲明的數據可以動態綁掉到DOM上；原生的JavaScript ES6中有[模板字符串(template literal)](https://developer.mozilla.org/zh-TW/docs/Web/JavaScript/Reference/Template_literals)，讓使用者可以在JavaScript中同時書寫HTML標籤內容與程式邏輯，寫法為使用`${...}`將程式邏輯包裹起來，在頁面渲染時僅保留邏輯處理後的結果。

```JavaScript

const radius = 15
const PI = 3.14
const message = `The circle's radius is ${radius} cm, and the area of the circle is ${ radius * radius * PI } cm^2.`

console.log(message) // The circle's radius is 15 cm, and the area of the circle is 760.5 cm^2.

```

Vue的模板語言使用`{{...}}`來包裹響應式數據、計算屬性、函數執行結果等內容，並將結果轉換成DOM並顯示在頁面上。

```Javascript
<span>Message: {{ msg }}</span> // Message: Hello World

<span>Tom is too {{ weight > 80 ? 'fat' : 'thin' }}.</span>  // Tom is too fat.

<span>Today is {{ GetDayofWeek(Date.now()) }}.</span> // Today is Monday.
```

每個模板語法中綁定的對象僅支持單一表達式，最簡單的方式是開表達式是否可以放在函式的`return`值中，以下幾種範例皆是無效的。

```Javascript
{{ var height = 100 }}

{{ if(weight > 80) { return 'fat' } }} // 需用三源運算子表達
```

## Directive介紹

Directive(指令)為帶有`v-`前輟的特殊attribute，在Vue中提供許多內建的Directive(指令)，像是`v-bind`、`v-model`、`v-if`、`v-for`等等，也可由使用者定義不同的Directive (指令)，並透過`createApp({}).directive('directiveName', {...實現內容})`來進行註冊。

### 常用Directive介紹

> v-bind

用來進行一個或多個attribute的綁定，也用於子組件的prop參數綁定使用，可用`:attribute`來縮寫。

```Javascript

<img v-bind:src="imgSrc" />

<img :src="imgSrc" />

<children v-bind:name="initialName"></children>

<children :name="initialName"></children>

```

> v-on

用於將事件監聽器綁定到元素上，使用方法為`v-on:事件名稱`，可簡寫為`@事件名稱`

```JavaScript

<button v-on:click="clickMe">請按我</button>

<button @click="clickMe'>請按我</button>

<input v-on:input="onInput" />

<input @input="onInput" />

```

> v-model

用於表單輸入元素或子組件間的雙向綁定，其等同於同時使用`v-bind`與`v-on`。

```JavaScript

<input v-model="text" />

<input v-bind:value="text" v-on:input="updateValue" />

```

> v-if

當頁面需要根據不同判斷式決定顯示的區塊時使用，通常搭配`v-else`、`v-else-if`做使用；隱藏時其效果等於css的display:none，因此每次發生條件改變時都會觸發頁面區塊重新渲染，所以不適用於頻繁變更顯示邏輯的區塊。

```JavaScript

<span v-if="age < 20"> He is a young man.</span>

<span v-else-if="age > 20 && age < 60">He is middle-age man.</span>

<span v-else>He is old man.</span>

```

> v-show

當頁面需要根據不同判斷式決定顯示的區塊時使用，隱藏時其效果等於css的visibility: hidden，因此每次發生條件改變時緊控制元素是否出現而無須重新渲染，所以適用於頻繁變更顯示邏輯的區塊。

```

<span v-show="isAuth">I'm authorized.</span>

```

> v-for

當頁面發生重複區塊的內容時，為避免重複書寫相同內容多次，後續修改時不容易維護，可以使用`v-for`來處理，其效果與for迴圈相當，可以遍歷陣列中的所有元素，並產生對應的顯示內容，通常會提供key值作為不同元素的標示。

```HTML
<ul>
  <li v-for="item in posts" :key="item.postId">{{ item.title }}</li>
</ul>

```

> v-html

綁定的變數本身若為一段HTML的區段，並且想正常的顯示在畫面上，而不是真實呈現原始內容的話，可以使用`v-html`，Vue在處理時會將變數轉換成正確的HTML標籤後顯示在畫面上。

```Javascript
// text = "<h1>Hellow</h1><p>I'm superman.</p>"
<div v-html="text"></div>
```

## 響應式數據(ref、reactive)介紹

## 計算屬性(Computed)介紹

## 事件綁定、修飾符(Modifiers)介紹

## 監聽器(Wacth、WatchEffect)介紹

## 生命週期介紹

# 課後練習