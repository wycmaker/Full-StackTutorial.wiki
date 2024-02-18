# Outline

* 監聽器(Wacth)介紹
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

  /**
   * 加入深度監聽的設定，修改任一索引或異動排序都會觸發
   * 任一索引或異動排序 => 新舊數值為相同的
   * 替換整個物件 => 新舊數值可看出差異
  */
  watch(orderList, (newValue, oldValue) => {
    console.log(newValue, oldValue)
  }, {
    deep: true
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

  /**
   * 加入深度監聽的設定，修改任一屬性都會觸發
   * 單純更改屬性 => 新舊數值為相同的
   * 替換整個物件 => 新舊數值可看出差異
  */
  watch(person, (newValue, oldValue) => {
    console.log(newValue, oldValue)
  }, {
    deep: true
  })

</script>

```

### 監聽使用`reactive`定義的屬性

> 使用reactive定義陣列

```JavaScript

<template>
  <div>
    <h1>ref定義陣列</h1>
    <h2>排隊順序為：{{ orderList.map(r => r.name).join('=>') }}</h2>
    <button @click="changeFirst">替換第一位</button>
    <button @click="changeOrder">更改順序</button>
    <button @click="insertPerson">插隊</button>
    <button @click="changeAll">替換隊伍</button>
  </div>
</template>

<script setup>
  import { reactive, watch } from 'vue'

  const orderList = reactive([ 
    { name: '小明' }, 
    { name: '小華' } , 
    { name: '小美' } ])

  const changeFirst = () => {
    orderList[0].name = '小張'
  }

  const changeOrder = () => {
    orderList.reverse()
  }

  const insertPerson = () => {
    orderList.splice(2, 0, '小李')
  }

  const changeAll = () => {
    orderList.splice(0)
    Object.assign(orderList, [ 
    { name: '小李' }, 
    { name: '小華' } , 
    { name: '小美' } ])
  }

  // 使用reactive定義的數據使用watch時，預設會啟用深度監聽，可以透過配置項手動關閉
  watch(orderList, (newValue, oldValue) => {
    console.log('預設', newValue, oldValue)
  })

  watch(orderList, (newValue, oldValue) => {
    console.log('關閉深度監聽', newValue, oldValue)
  }, {
    deep: false
  })

</script>

```

> 使用reactive定義物件

```Javascript

<template>
  <div>
    <h1>{{ person.name }} is {{ person.age }} years old</h1>
    <button @click="changeName">更改名字</button>
    <button @click="changeAge">更改年齡</button>
    <button @click="changeHeight">變矮</button>
    <button @click="changePerson">換人</button>
  </div>
</template>

<script setup>
  import { reactive, watch } from 'vue'

  const person = reactive({
    name: 'Jackson',
    gender: 'male',
    age: 26,
    shape: {
      height: 178,
      weight: 70
    }
  })

  const changeName = () => {
    person.name = 'Alex'
  }

  const changeAge = () => {
    person.age++
  }

  const changeHeight = () => {
    person.shape.height = 175
  }

  const changePerson = () => {
    Object.assign(person, { name: 'Ben', gender: 'male', age: 30, shape: { height: 169, weight: 75 } })
  }

  // 使用reactive定義的數據使用watch時，預設會啟用深度監聽，可以透過配置項手動關閉
  watch(person, (newValue, oldValue) => {
    console.log('預設', newValue, oldValue)
  })

  
  watch(person, (newValue, oldValue) => {
    console.log('關閉深度監聽', newValue, oldValue)
  }, {
    deep: false
  })
</script>

```

### 監聽`getter`函數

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

  
  watch(() => orderList.value[0], (newValue, oldValue) => {
    console.log('watch first', newValue, oldValue)
  })

  // 透過getter函數監聽整體物件，僅替換整體物件時才會觸發
  watch(() => orderList.value, (newValue, oldValue) => {
    console.log('watch all', newValue, oldValue)
  })

  // 深度監聽，有任何變更接觸發改變
  watch(orderList, (newValue, oldValue) => {
    console.log('watch all deep', newValue, oldValue)
  }, {
    deep: true
  })

</script>

```

> 使用reactive定義陣列

``` JavaScript

<template>
  <div>
    <h1>reactive定義陣列</h1>
    <h2>排隊順序為：{{ orderList.map(r => r.name).join('=>') }}</h2>
    <button @click="changeFirst">替換第一位</button>
    <button @click="changeOrder">更改順序</button>
    <button @click="insertPerson">插隊</button>
    <button @click="changeAll">替換隊伍</button>
  </div>
</template>

<script setup>
  import { reactive, watch } from 'vue'

  const orderList = reactive([ 
    { name: '小明' }, 
    { name: '小華' } , 
    { name: '小美' } ])

  const changeFirst = () => {
    orderList[0].name = '小張'
  }

  const changeOrder = () => {
    orderList.reverse()
  }

  const insertPerson = () => {
    orderList.splice(2, 0, '小李')
  }

  const changeAll = () => {
    orderList.splice(0)
    Object.assign(orderList, [ 
    { name: '小李' }, 
    { name: '小華' } , 
    { name: '小美' } ])
  }

  // 監聽陣列第一個數值，僅替換整體屬性才觸發
  watch(() => orderList[0], (newValue, oldValue) => {
    console.log('watch first', newValue, oldValue)
  })

  // 監聽陣列第一個數值(深度監聽)，更改任何屬性或物件皆觸發
  watch(() => orderList[0], (newValue, oldValue) => {
    console.log('watch first with deep', newValue, oldValue)
  }, {
    deep: true
  })

  // 監聽陣列第一個數值的name屬性
  watch(() => orderList[0].name, (newValue, oldValue) => {
    console.log('watch first name', newValue, oldValue)
  })

  // 深度監聽，有任何變更接觸發改變
  watch(orderList, (newValue, oldValue) => {
    console.log('watch all', newValue, oldValue)
  })

</script>

```

> 使用ref定義物件

```Javascript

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

  // 監聽name屬性變更
  watch(() => person.value.name, (newValue, oldValue) => {
    console.log('watch name', newValue, oldValue)
  })

  // 監聽age屬性變更
  watch(() => person.value.age, (newValue, oldValue) => {
    console.log('watch age', newValue, oldValue)
  })

  // 透過getter函數監聽整體物件，僅替換整體物件時才會觸發
  watch(() => person.value, (newValue, oldValue) => {
    console.log('watch all', newValue, oldValue)
  })

  // 深度監聽，有任何變更接觸發改變
  watch(person, (newValue, oldValue) => {
    console.log('watch all deep', newValue, oldValue)
  }, {
    deep: true
  })

</script>

```

> 使用reactive定義物件

```JavaScript

<template>
  <div>
    <h1>{{ person.name }} is {{ person.age }} years old</h1>
    <button @click="changeName">更改名字</button>
    <button @click="changeAge">更改年齡</button>
    <button @click="changeHeight">變矮</button>
    <button @click="changePerson">換人</button>
  </div>
</template>

<script setup>
  import { reactive, watch } from 'vue'

  const person = reactive({
    name: 'Jackson',
    gender: 'male',
    age: 26,
    shape: {
      height: 178,
      weight: 70
    }
  })

  const changeName = () => {
    person.name = 'Alex'
  }

  const changeAge = () => {
    person.age++
  }

  const changeHeight = () => {
    person.shape.height = 175
  }

  const changePerson = () => {
    Object.assign(person, { name: 'Ben', gender: 'male', age: 30, shape: { height: 169, weight: 75 } })
  }

  // 監聽name屬性變更
  watch(() => person.name, (newValue, oldValue) => {
    console.log('watch name', newValue, oldValue)
  })

  // 監聽age屬性變更
  watch(() => person.age, (newValue, oldValue) => {
    console.log('watch age', newValue, oldValue)
  })

  // 監聽height屬性變化
  watch(() => person.shape.height, (newValue, oldValue) => {
    console.log('watch height', newValue, oldValue)
  })

  // 透過getter函數監聽整體物件，須設定為deep深度監聽替換物件時才會觸發
  watch(() => person, (newValue, oldValue) => {
    console.log('watch all', newValue, oldValue)
  }, {
    deep: true
  })

  // reactive預設進行深度監聽
  watch(person, (newValue, oldValue) => {
    console.log('watch all deep', newValue, oldValue)
  })

</script>

```

### 監聽由1~3任意組合而成的陣列

```Javascript

<template>
  <div>
    <h2>點擊次數：{{ sum }}</h2>
    <button @click="addHitCount">點擊</button>
    <h2>The brand of Jackson's Car is {{ car.brand }}, it cost {{ car.price }}, it's {{ car.color }} car.</h2>
    <button @click="changeColor">變換顏色</button>
    <button @click="costPrice">折舊</button>
  </div>
</template>

<script setup>
  import { ref, reactive, watch } from 'vue'

  const sum = ref(0)

  const car = reactive({
    brand: 'kia',
    price: 1200000,
    color: 'white'
  })

  const addHitCount = () => {
    sum.value++
  }

  const changeColor = () => {
    car.color = 'black'
  }

  const costPrice = () => {
    car.price -= 50000
  }

  watch([sum, car, () => car.color], (newValue, oldValue) => {
    console.log(newValue, oldValue)
  })

</script>

```

### weatchEffect介紹

> 可以無需指定需要監聽的屬性，只要頁面屬性有變更且在回調函數中有定義屬性或屬性的相關操作，就會觸發回調函式，在程式馬上會較為簡潔，但也不容易區分出各屬性回調的處理邏輯

```JavaScript

<template>
  <div>
    <h2>點擊次數：{{ sum }}</h2>
    <button @click="addHitCount">點擊</button>
    <h2>The brand of Jackson's Car is {{ car1.brand }}, it cost {{ car1.price }}, it's {{ car1.color }} car.</h2>
    <button @click="changeColor1">變換顏色</button>
    <button @click="costPrice1">折舊</button>
    <h2>The brand of Jackson's Car is {{ car2.brand }}, it cost {{ car2.price }}, it's {{ car2.color }} car.</h2>
    <button @click="changeColor2">變換顏色</button>
    <button @click="costPrice2">折舊</button>
  </div>
</template>

<script setup>
  import { ref, reactive, watch, watchEffect } from 'vue'

  const sum = ref(0)

  const car1 = ref({
    brand: 'honda',
    price: 1000000,
    color: 'white',
    idx: 0
  })

  const car2 = reactive({
    brand: 'kia',
    price: 1200000,
    color: 'white',
    idx: 0
  })

  const addHitCount = () => {
    sum.value++
  }

  const changeColor1 = () => {
    car1.value.color = 'black'
  }

  const costPrice1 = () => {
    car1.value.price -= 50000
  }

  const changeColor2 = () => {
    car2.color = 'black'
  }

  const costPrice2 = () => {
    car2.price -= 25000
  }

  watch([sum, () => car1.value.price, () => car2.price], (newValue) => {
    console.log('watch監聽', newValue)
  })

  watchEffect(() => {
    console.log("watchEffect 監聽 ref 資料 = " + sum.value);
    console.log("watchEffect 監聽 ref 物件 = ", car1.value.price);
    console.log("watchEffect 監聽 reactive 物件 = ", car2.price);
  });

</script>

```

## 組件介紹

> 在Vue中透過組件可以將頁面拆分為許多不同的區塊，並將這些區塊視為一個單元，透過不同單元可以組合出不一樣的頁面效果；拆分成組件的好處是通常一個系統會有固定的layout或類似的功能項目，將這些內容拆分為組件後，可以進行複用，可以在後續維護上降低維護的成本，避免在多個地方使用相同頁面或邏輯，卻發生有部分項目未更改到而造成Bug的情形

![58p0neof](https://github.com/wycmaker/Full-StackTutorial/assets/55441312/71f4af14-bb2f-4337-a06b-47dd89ca5be7)

> Vue組件的內容包含三個主要的區塊，一個template區塊負責頁面UI的呈現，一個或多個script區塊負責定義響應式數據與邏輯處理，一個或多個style區塊負責UI的美化；script區塊根據不同的情境可分為三種寫法(Option API、Composition API、Setup語法糖)；style區塊為了避免組件間CSS互相影響，通常會加入scoped或module屬性。

### 組件的命名與使用方式

> 通常組件的名稱會使用PascalCase(大駝峰)命名，在實際使用時會使用kebab-case(烤肉串式)命名；在使用組件時需要先進行註冊的動作，註冊的方式可以區分為區域註冊與全域註冊

![1708271590957](https://github.com/wycmaker/Full-StackTutorial/assets/55441312/cdf9dfc0-315b-46b7-a9b0-ed45b4bb6294)

> 區域註冊

```JavaScript

<template>
  <div style="text-align: center;">
    <watch-effect-example></watch-effect-example>
    <component :is="WatchEffectExample"></component>
  </div>
</template>

<script setup>
  import WatchEffectExample from '@/components/WatchEffectExample.vue';
</script>

```

> 全域註冊

```JavaScript

import WatchEffectExample from '@/components/WatchEffectExample.vue';

const app = createApp(App)

app.component('WatchEffectExample', WatchEffectExample)

```

### 組件間的溝通

> 父子組件間的溝通通常都過props(屬性)與emit(事件)進行；子組件會進行props的定義，父組件再透過`v-bind`將資料傳入子組件中；父組件會事先定義好異動傳入props屬性的函數，透過`v-on`將事件綁定到子組件身上，子組件再透過emit執行對應的更新操作

![semit](https://github.com/wycmaker/Full-StackTutorial/assets/55441312/1e6f4891-466a-44b2-94ce-6cac5707bad9)

> 萬一屬性與事件需要跨過子組件與更下一層的組件溝通時，會透過Provide/Inject的機制進行處理；父組件會先定義好屬性與事件，並放入至Provide中；底層組件需要使用時，再透過inject的方式注入屬性與事件即可在該組件中進行使用

![vue3_provide-1](https://github.com/wycmaker/Full-StackTutorial/assets/55441312/1646bc18-4aa8-46e0-9b96-2ea13fb53d58)

> 另一種跨組件的提供屬性與事件的方法為使用狀態管理器，目前vue3大部分被使用的狀態管理器有Vuex與Pinia，使用狀態管理器的好處是任何組件都可以使用狀態管理器中定義好的屬性與方法，沒有前後順序的問題

> Vuex運作機制

![0_xxKqiZvN9LDQUG-O](https://github.com/wycmaker/Full-StackTutorial/assets/55441312/ba22efc1-677a-43c0-89cc-98c24b7931d8)

> Pinia運作機制

![0_A-v2bOBYw0QhtXhp](https://github.com/wycmaker/Full-StackTutorial/assets/55441312/fb44d504-d145-40e4-a896-98d6c5e631c1)

> Vuex與Pinia的差異

![5647d0f221c153f357a1741e7ba35926e867d6](https://github.com/wycmaker/Full-StackTutorial/assets/55441312/c7bf2dd0-0e74-49d1-8189-c99a933a8238)

# 課後練習

1. 練習4種情境的watch使用

2. 練習watchEffect的使用

3. 在同一個案例中同時使用watch與watchEffect，並比較其差異
