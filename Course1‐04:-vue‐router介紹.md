# Outline
* Vue Router介紹
* hash與history模式
* Router定義與使用

## Vue Router介紹

> [Vue Router](https://router.vuejs.org/zh/introduction.html) 是 [Vue.js](https://cn.vuejs.org/) 的官方路由。 它與 Vue.js 核心深度集成，讓用 Vue.js 構建單頁應用變得輕而易舉，其功能包含：嵌套路由、動態路由、路由變數(param與query)、路由模式設定(hash mode與history mode)等。

![Vue概念圖 (1)](https://github.com/wycmaker/Full-StackTutorial/assets/55441312/4834de46-7a71-41ba-bd44-09dfd6d11063)

## hash與history模式

> hash mode

為Vue Router預設使用的路由模式，原理是透過location.hash與onHashChange來做路由的變更，通常會在網址列上看到【#】的符號，點擊後會跳到對應的錨點，並不會出發頁面的更新，並且會將切換紀錄保存下來，因此可以進行上下頁的切換

> history mode

需要由使用者手動定義才會生效，原理是採用HTML的History API來實現，切換頁面時，網址列的變更與傳統SSR的網站相同，會直接進行網址的變更且沒有【#】符號，因此會更加簡潔，但由於History API是較新的功能，因此在IE瀏覽器是不支援的。

|      |  hash mode   | history mode  |
|  :----:  |  :----:  | :----:  |
| 網址形式  | /#/pageName  | /pageName |
| 優點  |  不需要後端相對應的配置<br/>舊版的瀏覽器支援度較高 | 網址看起來比較漂亮<br/> |
| 缺點  | 只有#之後的網址才可使用<br/>網址寫法不夠簡潔<br/>與html區塊的錨點容易發生衝突  | 需要後端相對應的配置<br/>舊版瀏覽器支援度較低 |

## Router定義與使用

> History mode

```JavaScript

import { createRouter, createWebHistory } from 'vue-router'

// 引入路由頁面
import AboutPage from '@/components/AboutPage.vue'
const IndexPage = () => import('@/components/IndexPage.vue')

const router = createRouter({
  history: createWebHistory(import.meta.env.BASE_URL),
  routes: [
    {
      path: '/',
      component: IndexPage
    },
    {
      path: '/about',
      component: AboutPage
    }
  ]
})

export default router

```

> Hash mode

```JavaScript

import { createRouter, createWebHashHistory } from 'vue-router'

// 引入路由頁面
import AboutPage from '@/components/AboutPage.vue'
const IndexPage = () => import('@/components/IndexPage.vue')

const router = createRouter({
  history: createWebHashHistory(),
  routes: [
    {
      path: '/',
      component: IndexPage
    },
    {
      path: '/about',
      component: AboutPage
    }
  ]
})

export default router

```

> 動態路由與靜態路由

動態路由透過`() => import(...)`的方式進行引入，靜態路由透過`import ... from ...`的方式進行引入；當應用程式過大時，使用靜態路由在打包程式的過程中，會將整體JS放在同一個檔案中，會造成第一次載入網站時，花費較多的時間；透過動態路由可以讓打包程式時，依照路由使用到的組件進行JS檔案的切分，當使用者進入到頁面時，僅需載入當前路由相關的JS檔案，可以加快載入速度

> 多個router-view

* App.vue

```JavaScript

<script setup>
import { RouterView } from 'vue-router'
</script>

<template>
  <router-view name="header"></router-view>
  <router-view></router-view>
</template>

```

* router/index.js

``` JavaScript

import { createRouter, createWebHashHistory } from 'vue-router'

// 引入路由頁面
import BasicHeader from '@/layouts/BasicHeader.vue'
import AboutPage from '@/components/AboutPage.vue'
const IndexPage = () => import('@/components/IndexPage.vue')

const router = createRouter({
  history: createWebHashHistory(),
  routes: [
    {
      path: '/',
      // component: IndexPage
      components: {
        header: BasicHeader,
        default: IndexPage
      }
    },
    {
      path: '/about',
      // component: AboutPage
      components: {
        header: BasicHeader,
        default: AboutPage
      }
    }
  ]
})

export default router

```


