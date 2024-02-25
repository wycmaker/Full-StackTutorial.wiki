# Outline

* vue-toastification
* crypto-js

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

此[套件](https://cryptojs.gitbook.io/docs/)是用於在前端進行加解密計算的套件，通常在專案中會使用到AES加解密與SHA256的雜湊演算法(HASH)進行資料的編碼與處理。

* 編碼(Encode)
1. 不會將明文資訊的內容作變更，僅改變其呈現的方式
2. 採用對照表的形式進行編碼，只要對照表外洩，則編碼內容會被輕易地轉為正確內容，因此安全性最低
3. 常用的編碼方式為摩斯密碼、Base64、Url Encode

* 雜湊(Hash)
1. 將明文資訊轉換為無法理解或猜測出原始內容的密文，無法解密為原始明文資訊
2. 無論傳入的內容長度為何，都會轉為相同長度的密文(長度依雜湊演算法不同而有差異)
3. 在特定情況下，不同的明文產生的雜湊值會相同，稱之為「碰撞」，但發生的機率不高
4. 部分雜湊演算法已有對照表可以進行破解，如MD5；因此部分雜湊演算法提供鹽「salt」來減少被破解的機會
5. 常見的雜湊演算法有SHA、HMAC

* 加密(Encryption)
1. 將明文資訊轉換為無法理解或猜測出原始內容的密文，可透過解密取得原始明文資訊
2. 加解密都需要透過金鑰進行處理，明文與密文的關係為一對一，即是相同的明文無論加密多少是對應的密文都是相同的
3. 依加密的金鑰機制不同，分為對稱式與非對稱式加密兩種

|      |  對稱式加密   | 非對稱式加密  |
|  :----:  |  :----:  | :----:  |
| 金鑰  | 使用同一組金鑰進行加解密  | 分別有一組公鑰與私鑰進行加解密 |
| 安全性  | 較低  | 較高 |
| 加解密速度  | 較快  | 較慢 |
| 常見加密方式  | DES、3DES、AES  | RSA、ECC |

> 安裝

```powershell

npm install crypto-js --save

```

> 實作加解密函數(路徑為src/libs/crypto.js)

```JavaScript

import CryptoJS from 'crypto-js'

// 定義AES加密的key與iv，並透過sha256進行處理
const key = CryptoJS.SHA256(CryptoJS.enc.Utf8.parse('976aad01-1424-4148-b509-706073850d9e'))
const iv = CryptoJS.SHA256(CryptoJS.enc.Utf8.parse('6f0519e0-2473-4778-945c-8939d7f4c52f'))

export default {
  /**
   * 加密
   * @param {String} message 加密訊息
   * @returns 
   */
  encrypt: message => {
    const result = CryptoJS.AES.encrypt(message, key, {
      iv: iv,
      mode: CryptoJS.mode.CBC,
      padding: CryptoJS.pad.Pkcs7
    })
    return result.toString()
  },
  /**
   * 解密
   * @param {String} message 解密訊息
   * @returns 
   */
  decrypt: message => {
    const text = CryptoJS.AES.decrypt(message, key, {
      iv: iv,
      mode: CryptoJS.mode.CBC,
      padding: CryptoJS.pad.Pkcs7
    })
    return text.toString(CryptoJS.enc.Utf8)
  },
  /**
   * 加密為HexText
   * @param {String} message 加密訊息
   * @returns 
   */
  encryptToHex: message => {
    const result = CryptoJS.AES.encrypt(message, key, {
      iv: iv,
      mode: CryptoJS.mode.CBC,
      padding: CryptoJS.pad.Pkcs7
    })
    return result.ciphertext.toString()
  },
  /**
   * 從HexText解密
   * @param {String} message 解密訊息
   * @returns 
   */
  decryptFromHex: message => {
    const text = CryptoJS.AES.decrypt(CryptoJS.enc.Base64.stringify(CryptoJS.enc.Hex.parse(message)), key, {
      iv: iv,
      mode: CryptoJS.mode.CBC,
      padding: CryptoJS.pad.Pkcs7
    })
    return text.toString(CryptoJS.enc.Utf8)
  }
}

```

> 在組件中使用

```JavaScript

<template>
  <div>
    <h1>訊息： {{ text }}</h1>
    <button @click="encryptText">加密(Base64)</button>
    <button @click="decryptText">解密(Base64)</button>

    <h1>訊息： {{ text1 }}</h1>
    <button @click="encryptHex">加密(Hex)</button>
    <button @click="decryptHex">解密(Hex)</button>
  </div>
</template>

<script setup>
  import crypto from '@/libs/crypto.js'
  import { ref } from 'vue'

  const text = ref('Hello world!!')

  const encryptText = () => {
    text.value = crypto.encrypt(text.value)
  }

  const decryptText = () => {
    text.value = crypto.decrypt(text.value)
  }

  const text1 = ref('Hello world!!')

  const encryptHex = () => {
    text1.value = crypto.encryptToHex(text1.value)
  }

  const decryptHex = () => {
    text1.value = crypto.decryptFromHex(text1.value)
  }
</script>

```


# 課後練習

1. 安裝vue-toastification套件並在頁面上使用

2. 安裝crypto-js套件並實作AES加解密