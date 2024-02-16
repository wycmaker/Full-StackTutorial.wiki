# Outline
* 模板語法介紹
* Directive介紹
* 響應式數據(ref、reactive)介紹
* 計算屬性(Computed)介紹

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

> MVVM(Model-View-ViewModel)架構

由數據來驅動 View 的更新，當資料改變時，UI 自動更新，也可透過UI上的操作來觸發ViewModel的更新，再反饋回View的呈現。

![cce6ef00-f629-11ea-8b0c-08aa05ec3952](https://github.com/wycmaker/Full-StackTutorial/assets/55441312/a132bd45-352c-48ba-83a4-5bca62246345)

> Vue中的MVVM

* View：在SFC中的Template區塊

* ViewModel：定義為`ref`、`reactive`的變數

* Model：從外部檔案或API取得的資料

透過`ref`、`reactive`可實現資料更新時，自動同步更新頁面呈現內容的功能

> ref介紹

在[官方文件](https://cn.vuejs.org/guide/essentials/reactivity-fundamentals.html#ref)中表示使用Composition API時，建議使用`ref`作為響應式數據變數的宣告，`ref`可同時用於一般數值型態、陣列、物件；更新數值時，需用`.value`來做數值的更新，才能確保該數據資料繼續保持響應式數據的特性。

```JavaScript

const number = ref(0)  // 一般數值型態

number.value = 1  // 修改數值時需用.value進行賦值

number = 2  // 在script區塊內數值可正常更新，由於失去的響應式的特性，因此畫面不會更新

const idArr = ref([0, 1, 2])  //陣列

const obj = ref({ brand: 'Audi', price: 2000000 })  //物件

```

> reactive介紹

[reactive](https://cn.vuejs.org/guide/essentials/reactivity-fundamentals.html#reactive)僅能用於宣告物件與陣列的響應式數據，宣告後會轉為Proxy物件，賦值的方式與`ref`不同，區分為單一屬性的變更與整個物件或陣列的變更；單一屬性的變更採直接更新對應的value；整個物件或陣列的變更則需要透過`Object.assign(...)`來作賦值，才能確保其響應式的效果

```JavaScript

const number = reactive(0)  // 一般數值型態會報錯

const idArr = reactive([0, 1, 2])  //陣列

const obj = reactive({ brand: 'Audi', price: 2000000 }) //物件

obj.brand = 'Benz'  // 修改單一屬性


// 以下為錯誤的賦值方式

Object.assign(obj, { brand: 'Benz', price: 2500000 })  // 替換整個物件

obj = { brand: 'Benz', price: 2500000 }  // 直接賦值會失去響應式

obj = reactive({ brand: 'Benz', price: 2500000 })  // 雖然宣告為reactive，但與原始物件不同，也會失去響應式效果

```

## 計算屬性(Computed)介紹

雖然Vue的模板語法中可以撰寫JavaScript的邏輯，但當邏輯過於複雜或長度過長時，對於頁面的維護上較為不易，因此這類情況通常採用計算屬性([Computed](https://cn.vuejs.org/guide/essentials/computed.html))來處理；Vue的模板語法中可以將複雜邏輯提取成方法，計算屬性與方法的最大差別為計算屬性可以緩存狀態，當計算屬性關連到的響應式數據被更新時，才會觸發計算屬性的更新，呼叫多次時，僅會執行一次Getter的函數；方法則無緩存功能，在頁面上若多次被使用，就會執行多次方法，因此若為重複內容的邏輯需顯示在畫面上，較為推薦使用計算屬性。

```JavaScript

// 單純只有getter的計算屬性
const isOldMan = computed(() => {
  return age.value > 60
})

// 同時使用getter與setter
const bindValue = computed({
  get() {
    return age.value
  },
  set(newValue) {
    age.value = newValue
  }
})

```

# 課後練習

1. 練習ref與reactive變數宣告與更新變數值的方法

2. 實作一個簡單的計算屬性(computed)範例並比較其與方法(method)的差異

3. 使用`v-if`與`v-for`進行畫面的渲染