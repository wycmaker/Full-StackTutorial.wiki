# Outline
* Element Plus
* @element-plus/icons-vue

# 內文

## Element Plus

此套件是基於Vue3開發的開源UI框架，提供一套易於使用的前端UI組件，讓使用者可以快速搭建一個前端項目

> 安裝

```powershell

npm install element-plus --save

```

> 完整引入

```JavaScript

import { createApp } from 'vue'
import App from './App.vue'

import ElementPlus from 'element-plus'
import 'element-plus/dist/index.css'

const app = createApp(App)

app.use(ElementPlus)
app.mount('#app')

```

> 設定語系(預設為英文)

* 在main.js中設定

```JavaScript

import { createApp } from 'vue'
import App from './App.vue'

import ElementPlus from 'element-plus'
import 'element-plus/dist/index.css'

// 引用需要的語系
import znTw from 'element-plus/dist/locale/zh-tw.mjs'

const app = createApp(App)

app.use(ElementPlus, {
  // 設定語系
  locale: znTw 
})
app.mount('#app')

```

* 在App.vue設定

```JavaScript

<template>
  <el-config-provider :locale="locale">
    <table-example></table-example>
  </el-config-provider>
</template>

<script setup>
  import { ref } from 'vue'
  import { ElConfigProvider } from 'element-plus'
  import TableExample from '@/components/TableExample.vue'
  import znTw from 'element-plus/dist/locale/zh-tw.mjs'

  const locale = ref(znTw)
  
</script>

```

> 使用ElMessageBox方式

```JavaScript

<template>
  <div>
    <button @click="showAlert">Alert視窗</button>
    <button @click="showConfirm">Confirm視窗</button>
  </div>
</template>

<script setup>
  import { ElMessageBox } from 'element-plus'

  const showAlert = () => {
    ElMessageBox.alert('content', 'title')
  }

  const showConfirm = () => {
    ElMessageBox.confirm('content', 'title').then(() => {
      console.log('點擊確定')
    }).catch(() => {
      console.log('點擊取消')
    })
  }
</script>

```

> 使用loading的方式

* 透過v-loading顯示loading

```JavaScript

<template>
  <div>
    <div style="width: 200px;height: 200px;" v-loading="loading"></div>
  </div>
</template>

<script setup>
  import { ref, onMounted } from 'vue'

  const loading = ref(false)

  onMounted(() => {
    loading.value = true
  })
</script>

```

* 使用程式控制

```JavaScript

<template>
  <div>
    <div style="width: 200px;height: 200px;" class="loading"></div>
  </div>
</template>

<script setup>
  import { onMounted } from 'vue'
  import { ElLoading } from 'element-plus'

  const option = {
    lock: true,  // 是否鎖定
    background: 'rgba(255, 255, 255, 0.7)',  // 背景顏色
    target: '.loading', // 判斷綁定的依據(類似querySelector)
  }

  let loading 
  onMounted(() => {
    loading = ElLoading.service(option)

    setTimeout(() => {
      loading.close()
    }, 3000)
  })
</script>

```

## @element-plus/icons-vue

此套件是與Element-Plus套件搭配的icon組件庫，需要額外下載此套件才可使用

> 安裝

```powershell

npm install @element-plus/icons-vue

```

> 註冊方式

* 全局註冊

```

import { createApp } from 'vue'
import App from './App.vue'

import ElementPlus from 'element-plus'
import 'element-plus/dist/index.css'
// 引用需要的語系
import znTw from 'element-plus/dist/locale/zh-tw.mjs'

import * as ElementPlusIconsVue from '@element-plus/icons-vue'

const app = createApp(App)

app.use(ElementPlus, {
  // 設定語系
  locale: znTw
})

for (const [key, component] of Object.entries(ElementPlusIconsVue)) {
  app.component(key, component)
}

app.mount('#app')

```

* 區域註冊

```JavaScript

<template>
  <div>
    <el-icon :size="20">
      <Crop />
    </el-icon>
  </div>
</template>

<script setup>
  import { Crop } from '@element-plus/icons-vue'
</script>

```

# 課後練習

1. 安裝element-plus與@element-plus/icons-vue並進行註冊

2. 練習設定element-plus語系的兩種寫法

3. 練習使用element-plus的ElMessageBox與ElLoading

4. 練習在專案中使用icon