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

```HTML
<span>Message: {{ msg }}</span> // Message: Hello World

<span>Tom is too {{ weight > 80 ? 'fat' : 'thin' }}.</span>  // Tom is too fat.

<span>Today is {{ GetDayofWeek(Date.now()) }}.</span> // Today is Monday.
```

## Directive介紹

## 響應式數據(ref、reactive)介紹

## 計算屬性(Computed)介紹

## 事件綁定、修飾符(Modifiers)介紹

## 監聽器(Wacth、WatchEffect)介紹

## 生命週期介紹

# 課後練習