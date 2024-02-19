# Outline
* Vue Router介紹
* hash與history模式
* Router定義與使用 

# 內文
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

> 安裝

```shell
npm install vue-router@4
```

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

> 註冊Vue Router

* main.js

```JavaScript

import router from './router'

const app = createApp(App)

app.use(router)

```

* App.vue

```JavaScript

<template>
  <router-view></router-view>
</template>

```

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

> 嵌套路由

* AboutPage.vue

```JavaScript

<template>
  <div>
    <h1>關於我們頁面</h1>
    <template v-for="item in itemList">
      <router-link to="/about/detail">{{ item.title }}</router-link>
    </template>
    <br/>
    <router-view></router-view>
  </div>
</template>

<script setup>
  import { ref } from 'vue'
  import { RouterLink, RouterView } from 'vue-router'

  const itemList = ref([
    { title: 'item1', content: 'test1' },
    { title: 'item2', content: 'test1' },
    { title: 'item3', content: 'test1' },
  ])
</script>

```

* router/index.js

```JavaScript

import { createRouter, createWebHashHistory } from 'vue-router'

// 引入路由頁面
import BasicHeader from '@/layouts/BasicHeader.vue'
import AboutPage from '@/components/AboutPage.vue'
import DetailPage from '@/components/DetailPage.vue'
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
      },
      children: [
        {
          path: 'detail',
          component: DetailPage
        }
      ]
    }
  ]
})

export default router

```

> 傳遞參數的方法

1. query：會在網址列上方產生QueryString，再透過`useRoute()`取得其中query中定義的資料

* AboutPage.vue

```JavaScript

<template>
  <div>
    <h1>關於我們頁面</h1>
    <template v-for="item in itemList">
      <router-link :to="`/about/detail?title=${item.title}&content=${item.content}`">{{ item.title }}</router-link>
    </template>
    <br/>
    <router-view></router-view>
  </div>
</template>

```

* Detail.vue

```JavaScript

<template>
  <div>
    <h1>我是細節</h1>
    <p>Title is {{ route.query.title }}</p> 
    <p>Content is {{ route.query.content }}</p>
  </div>
</template>

<script setup>
  import { useRoute } from 'vue-router'

  const route = useRoute()
</script>

```

2. params：會在路由定義時使用`:屬性`來定義params，再透過`useRoute()`取得其中params中定義的資料

* router/index.js

```JavaScript

    {
      path: '/about',
      components: {
        header: BasicHeader,
        default: AboutPage
      },
      children: [
        {
          path: 'detail/:title/:content',
          component: DetailPage
        }
      ]
    }

```

* AboutPage.vue

```JavaScript

<template>
  <div>
    <h1>關於我們頁面</h1>
    <template v-for="item in itemList">
      <router-link :to="`/about/detail/${item.title}/${item.content}`">{{ item.title }}</router-link>
    </template>
    <br/>
    <router-view></router-view>
  </div>
</template>

```

* DetailPage.vue

```JavaScript

<template>
  <div>
    <h1>我是細節</h1>
    <p>Title is {{ route.params.title }}</p> 
    <p>Content is {{ route.params.content }}</p>
  </div>
</template>

<script setup>
  import { useRoute } from 'vue-router'

  const route = useRoute()
</script>

```

3. props: true：路由的`route.params`會視為組件的props進行參數的傳遞

* router.js

```JavaScript

    {
      path: '/about',
      components: {
        header: BasicHeader,
        default: AboutPage
      },
      children: [
        {
          path: 'detail/:title/:content',
          component: DetailPage,
          // 設定為true => 將route.params內容傳遞給組件定義的props
          // props: true
          // 透過函式指定要傳給組件props的內容
          props: (route) => route.params
        }
      ]
    }

```

* AboutPage.vue

```JavaScript

<template>
  <div>
    <h1>關於我們頁面</h1>
    <template v-for="item in itemList">
      <router-link :to="`/about/detail/${item.title}/${item.content}`">{{ item.title }}</router-link>
    </template>
    <br/>
    <router-view></router-view>
  </div>
</template>

```

* DetailPage.vue

```JavaScript

<template>
  <div>
    <h1>我是細節</h1>
    <p>Title is {{ props.title }}</p> 
    <p>Content is {{ props.content }}</p>
  </div>
</template>

<script setup>
  import { defineProps } from 'vue'

  const props = defineProps({
    title: {
      type: String,
      default: ''
    },
    content: {
      type: String,
      default: ''
    }
  })
</script>

```

> 透過程式控制路由

1. router.push(...)：透過加入路由進行頁面的跳轉，使用此方式進行路由的跳轉，瀏覽器會加入歷史紀錄，因此可以進行上下頁的切換

2. router.replace(...)：直接替換當前的網址，瀏覽器不會加入歷史紀錄，因此會無法做上下頁的切換

```JavaScript

<template>
  <div>
    <h1>關於我們頁面</h1>
    <template v-for="item in itemList">
      <!-- <router-link :to="`/about/detail/${item.title}/${item.content}`">{{ item.title }}</router-link> -->
      <!-- <router-link :to="`/about/detail?title=${item.title}&content=${item.content}`">{{ item.title }}</router-link> -->
      <button @click="changePage(item.title, item.content)">{{ item.title }}</button>
    </template>
    <br/>
    <router-view></router-view>
  </div>
</template>

<script setup>
  import { ref } from 'vue'
  import { RouterLink, RouterView, useRouter } from 'vue-router'

  const itemList = ref([
    { title: 'item1', content: 'test1' },
    { title: 'item2', content: 'test2' },
    { title: 'item3', content: 'test3' },
  ])


  const router = useRouter()
  const changePage = (title, content) => {
    if(title === 'item1') router.replace(`/about/detail/${title}/${content}`)
    else router.push(`/about/detail/${title}/${content}`)
  }
</script>

```

3. router.go(number)：跳轉至指定的瀏覽紀錄，大於1則表示跳轉到後面的瀏覽紀錄，小於1則跳轉到之前的瀏覽紀錄

```JavaScript

<template>
  <button @click="goForward">forward</button>
  <button @click="goAfter">after</button>
  <br/>
  <router-view name="header"></router-view>
  <router-view></router-view>
</template>

<script setup>
import { RouterView, useRouter } from 'vue-router'

const router = useRouter()

const goForward = () => {
  router.go(-1)
}

const goAfter = () => {
  router.go(1)
}
</script>

```

# 課後練習

1. 建立一個未配置Vue Router的專案，並手動安裝Vue Router與完成相關配置

2. 練習普通路由與嵌套路由

3. 練習路由傳遞參數的3種方式

4. 練習使用JavaScript控制路由的跳轉