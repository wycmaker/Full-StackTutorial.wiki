# Outline

* vue-toastification
* crypto-js
* axios

# 內文

## vue-toastification

此套件是當前端頁面發生錯誤或提醒使用者資料變更狀態時使用，可設定成功、警告與錯誤訊息等，並可指定訊息出現的時間、位置等相關設定。

> 安裝

```powershell

npm install --save vue-toastification@next

```

> 引入套件(在main.js中引入)

```JavaScript

import Toast from 'vue-toastification'
import 'vue-toastification/dist/index.css'

app.use(Toast)

```

> 實作共用函式(路徑為src/libs/toast.js)

```JavaScript

import { useToast, POSITION } from 'vue-toastification'

const toast = useToast()

const options = {
  timeout: 1500, // 顯示時間
  position: POSITION.BOTTOM_CENTER, // 顯示位置
  draggable: false, // 是否可以拖曳
  showCloseButtonOnHover: true // 當hover時顯示關閉按鈕
}

export default {

  /**
   * 提醒成功訊息
   * @param {String} message 顯示訊息
   */
  success: message => {
    toast.success(message, options)
  },
  /**
   * 提醒警告訊息
   * @param {String} message 顯示訊息
   */
  warning: message => {
    toast.warning(message, options)
  },
  /**
   * 提醒錯誤訊息
   * @param {String} message 顯示訊息
   */
  error: message => {
    toast.error(message, options)
  },
  /**
   * 提醒資訊訊息
   * @param {String} message 顯示訊息
   */
  info: message => {
    toast.info(message, options)
  }
}

```

> 在組件中使用

```JavaScript

<template>
  <div>
    <button @click="showInfo">資訊</button>
    <button @click="showSuccess">成功</button>
    <button @click="showWarning">警告</button>
    <button @click="showError">錯誤</button>
  </div>
</template>

<script setup>
  import toast from '@/libs/toast'

  const showInfo = () => {
    toast.info('顯示資訊')
  }

  const showSuccess = () => {
    toast.success('成功訊息')
  }

  const showWarning = () => {
    toast.warning('警告訊息')
  }

  const showError = () => {
    toast.error('錯誤訊息')
  }
</script>

```

## crypto-js



# 課後練習

1. 安裝vue-toastification套件並在頁面上使用

2. 安裝crypto-js套件並實作AES加解密

3. 安裝axios套件並成功串接API