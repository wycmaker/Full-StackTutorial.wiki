# Outline

* 監聽器(Wacth)介紹
* 生命週期介紹與使用方式
* 組件介紹

# 內文

## 監聽器(Wacth)介紹

> watch當被監視的屬性變化時，回調函數自動調用，進行相關操作；若被監聽的屬性沒有發生變化時，回調函數則不會調用，watch的寫法為watch(數據來源, 回調函數, 配置項)，根據使用情境有下列四種數據來源：
1. 監聽使用`ref`定義的屬性
2. 監聽使用`reactive`定義的屬性
3. 監聽`getter`函數
4. 監聽由1~3任意組合而成的陣列

### 監聽使用`ref`定義的屬性

> 使用ref定義基本數值
```Javascript

<template>
  <div>
    <h1>ref定義基本數值</h1>
    <h2>Sum is {{ sum }}</h2>
    <button @click="updateSum">增加數值</button>
  </div>
</template>

<script setup>
  import { ref, watch } from 'vue'

  const sum = ref(0)
  
  const updateSum = () => {
    sum.value++
  }

  watch(sum, (newValue, oldValue) => {
    console.log(`watch !!\nSum is ${newValue}`)
  }, {
    immediate: false,  // 設為true在頁面渲染時即會觸發一次；設為false需要數據變更才會觸發
    deep: false,
  })
</script>
```
> 使用ref定義陣列

```JavaScript

<template>
  <div>
    <h1>ref定義陣列</h1>
    <h2>排隊順序為：{{ orderList.join('=>') }}</h2>
    <button @click="changeFirst">替換第一位</button>
    <button @click="changeOrder">更改順序</button>
    <button @click="insertPerson">插隊</button>
    <button @click="changeAll">替換隊伍</button>
  </div>
</template>

<script setup>
  import { ref, watch } from 'vue'

  const orderList = ref([ '小明', '小華', '小美' ])

  const changeFirst = () => {
    orderList.value[0] = '小張'
  }

  const changeOrder = () => {
    orderList.value = orderList.value.reverse()
  }

  const insertPerson = () => {
    orderList.value.splice(2, 0, '小李')
  }

  const changeAll = () => {
    orderList.value = [ '小李', '小華', '小美' ]
  }

  // 僅修改整體orderList對象時可觸發
  watch(orderList, (newValue, oldValue) => {
    console.log(newValue, oldValue)
  })

</script>

```

> 使用ref定義物件

```JavaScript

<template>
  <div>
    <h1>ref定義物件</h1>
    <h2>{{ person.name }} is {{ person.age }} years old</h2>
    <button @click="changeName">更改名字</button>
    <button @click="changeAge">更改年齡</button>
    <button @click="changePerson">換人</button>
  </div>
</template>

<script setup>
  import { ref, watch } from 'vue'

  const person = ref({
    name: 'Jackson',
    gender: 'male',
    age: 26
  })

  const changeName = () => {
    person.value.name = 'Alex'
  }

  const changeAge = () => {
    person.value.age++
  }

  const changePerson = () => {
    person.value = { name: 'Ben', gender: 'male', age: 30 }
  }

  // 僅修改整體person對象時可觸發
  watch(person, (newValue, oldValue) => {
    console.log(newValue, oldValue)
  })
</script>

```

### 監聽使用`reactive`定義的屬性

```Javascript



```

### 監聽`getter`函數

```Javascript

```

### 監聽由1~3任意組合而成的陣列

```Javascript

```

## 生命週期介紹與使用方式

## 組件介紹

# 課後練習
