# Outline
* Props And Emit
* Provide And Inject
* Pinia
# 內文

## Props And Emit

![semit](https://github.com/wycmaker/Full-StackTutorial/assets/55441312/1e6f4891-466a-44b2-94ce-6cac5707bad9)

> 使用defineProps([...])定義Props，不指定屬性的類型與預設值

```JavaScript

  const props = defineProps(['information', 'hitCount' ])

```

> 使用defineProps({...})定義Props，使用屬性作為key值，定義其類別與預設值，若傳入的參數型別錯誤在開發人員工具中會顯示警告

```JavaScript

  const props = defineProps({
    information: {
      type: Object,
      default: () => { return { title: '123', content: '456' } }
    },
    hitCount: {
      type: Number,
      default: 0
    }
  })

```

> 在子組件傳入參數的方式

```JavaScript

  <!-- 透過v-bind做props數據的綁定，複合名詞使用kabab-case表示 -->
  <child-component :information="information" :hit-count="hitCount"></child-component>

```

> 使用 defineEmits([...])定義Emit事件

```JavaScript

  const emits = defineEmits(['updateInformation', 'updateHitCount'])

```

> 在子組件綁定Emit事件的方式

```JavaScript

  <!-- 透過:屬性做props數據的綁定，@事件做Emit事件的綁定，複合名詞使用kabab-case表示 -->
  <child-component 
    :information="information" 
    :hit-count="hitCount" 
    @update-information="onUpdateInformationTitle"
    @update-hit-count="onUpdateHitCount"
  ></child-component>

```

> 透過v-model:屬性名稱進行雙向綁定

* 子組件

```JavaScript

  const props = defineProps({
    title: {
      type: String,
      default: ''
    },
    content: {
      type: String,
      default: ''
    },
    hitCount: {
      type: Number,
      default: 0
    }
  })

  const emits = defineEmits(['update:title', 'update:hitCount'])

  // 透過計算屬性的get, set函式完成更新父組件數值的功能
  const titleValue = computed({
    get() {
      return props.title
    },
    set(newValue) {
      emits('update:title', newValue)
    }
  })

  const hitCountValue = computed({
    get() {
      return props.hitCount
    },
    set(newValue) {
      emits('update:hitCount', newValue)
    }
  })

```

* 父組件

```JavaScript

  <child-component 
    v-model:title="information.title" 
    :content="information.content" 
    v-model:hit-count="hitCount"
  ></child-component>

```

## Provide And Inject

![vue3_provide-1](https://github.com/wycmaker/Full-StackTutorial/assets/55441312/1646bc18-4aa8-46e0-9b96-2ea13fb53d58)

> 使用provide('key', 'value)來定義提供的屬性或方法

```JavaScript

  // 分開定義
  provide('information', information)
  provide('hitCount', hitCount)
  provide('onUpdateInformationTitle', onUpdateInformationTitle)
  provide('addHitCount', addHitCount)

  // 定義成一個物件
  provide('service', {
    information: information,
    hitCount: hitCount,
    onUpdateInformationTitle: onUpdateInformationTitle,
    addHitCount: addHitCount
  })

```

> 使用inject('key')來注入屬性或方法，可直接在頁面上使用

```JavaScript

<template>
  <div :class="$style.parent">
    <h1>我是孫組件</h1>
    <input type="text" v-model="information.title" @input="onUpdateInformationTitle(information.title)" />
    <h3>title: {{ information.title }}</h3>
    <h3>content: {{ information.content }}</h3>
    <p>點擊次數：{{ hitCount }}</p>
    <button @click="addHitCount">點擊</button>
  </div>
</template>

<script setup>
  import { inject } from 'vue'

  // 分開注入
  const information = inject('information')
  const hitCount = inject('hitCount')
  const onUpdateInformationTitle = inject('onUpdateInformationTitle')
  const addHitCount = inject('addHitCount')

  // 透過解構賦值取得對應的注入項目
  const { information, hitCount, onUpdateInformationTitle, addHitCount } = inject('service')

</script>
```

## Pinia

![0_A-v2bOBYw0QhtXhp](https://github.com/wycmaker/Full-StackTutorial/assets/55441312/fb44d504-d145-40e4-a896-98d6c5e631c1)

> 安裝

```shell

npm install pinia

```

> 在main.js中註冊pinia服務

```JavaScript

import { createApp } from 'vue'
import App from './App.vue'
import { createPinia } from 'pinia'

const app = createApp(App)

const pinia = createPinia()
app.use(pinia)

app.mount('#app')

```

> 建立Pinia的store物件，通常會新增一個stores資料夾存放Pinia的store物件

```JavaScript

import { defineStore } from 'pinia'

export const userInformationStore = defineStore('informationStore', {
  // 定義儲存的屬性
  state: () => {
    return {
      information: {
        title: '今天不想上班',
        content: '每天工作都好多，什麼時候可以閒閒沒事做'
      },
      hitCount: 0
    }
  },
  // 若為複雜結構，可以透過定義getters來簡化使用屬性資料時的寫法
  getters: {
    title: state => {
      return state.information.title
    },
    content: state => {
      return state.information.content
    }
  },
  // 提供外不修改state中定義的屬性數值的方法
  actions: {
    updateInformationTitle(title) {
      this.information.title = title
    },
    addHitCount() {
      this.hitCount++
    }
  }
})

```

> 實際使用

```JavaScript

<template>
  <div :class="$style.parent">
    <h1>我是父組件</h1>
    <h3>title: {{ informationStore.title }}</h3>
    <h3>content: {{ informationStore.content }}</h3>
    <p>點擊次數：{{ informationStore.hitCount }}</p>
    <button @click="addHitCount">點擊</button>
  </div>
</template>

<script setup>
  import { userInformationStore } from '@/stores/information-store.js'
  import ChildComponent from '@/components/ChildComponent.vue'

  const informationStore = userInformationStore()

  const addHitCount = () => {
    informationStore.addHitCount()
  }
  
</script>

```

# 課後練習

1. 建立一個父子組件關係，並透過Props與Emit進行屬性的傳遞與更新

2. 建立一個三層式的組件關係(父 => 子 => 孫)，分別使用Props與Emit、Provide與Inject進行屬性的傳遞與更新

3. 建立一個Pinia的狀態管理器，並實際應用於不同的組建中