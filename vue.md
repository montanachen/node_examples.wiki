2018.04.05
# 新專案  vueproject
使用 git clone "address" 下載
```
PS D:\vue\montana\vue-project1> npm i --only=dev       (開發者模式 , 下載相關套件)
PS D:\vue\montana\vue-project1> npm i                  (使用者模式)
PS D:\vue\montana\vue-project1> npm run dev            (執行 vue)
```

執行 http://localhost:8080/#/blog                
最後兩行顯示
```
 DONE  Compiled successfully in 13678ms                                                                                                       08:51:22
 I  Your application is running here: http://localhost:8080
 (若無指定 listen , 則預設  8080 )
```



2018.04.03

* var , let , const 的差別
(1) var
```
x = 0
   :
   :
var x = 5  
```
var 將會提升至該變數之最前端 , 視同
```
var x = 0
   :
   :
x = 5  
```
(2) let
```
x = 0
   :
   :
let x = 5  
```
x = 0 那一行將出現 undefined

(3) const
被 const 指定的變數型態不能修改




2018.04.02

* 以 vue 改寫 blog 程式 
* **不能使用以往 "開啟新視窗" 的作法 , 需以網頁操作的思維做設計**

* 程式分為
* BlogDisp.vue (顯示所有紀錄 , 有一個 "Create" 的按鈕 [作為新增資料之用 , 按下就執行 BlogPost] ) 
* BlogPost.vue (在新網頁中輸入一筆新紀錄 , 有 "Save Data" 按鈕 , 按下就回 BlogDisp 畫面 , 顯示所有紀錄 [包含新增的一筆] ) 

* BlogShow.vue (在 BlogDisp 顯示的紀錄中 , 按下其中一筆則在原有網頁中顯示該筆的完整內容 , 並有 "Back" 按鈕 , 按下就重新顯示 BlogDisp 畫面 )
* BlogMain 主程式控制路由與引入前述的三個 vue ( import 與 components )

* BlogMain 的部分程式
```
  <blog-disp v-if="op==='disp'" :todos="todos" v-on:select="blogSelect"/>
  <blog-post v-if="op==='post'" v-on:post="blogPost"/>
  <blog-show v-if="op==='show'" :post="todos[todoIdx]" v-on:back="op='disp'"/>
```
第一行 : 若 op 為 disp 時,則執行 BlogDisp (因命名格式 html 的 blog-disp 就是代表 vue 的 BlogDisp.vue ) , 且程式中的 todos (前) 由 "todos" 代入 ; 當捕抓到 "event事件"的內容為 "select" (該事件由 BlogDisp.vue觸發)後即執行本程式(BlogMain.vue)的 blogSelect() 函數 ; 事件 select 只在 BlogDisp.vue 程式執行中才有效 

* BlogDisp 的部分程式 , 將主程式 (BlogMain.vue 的 todo  陣列引入)
```
  props: ['todos'],
```



=======================

2018.03.31

* 新增 vue 程式必須修改 src\router\index.js 內容 , 在 import 與 routes 兩項新增新程式的檔案名稱
* 思考如何將 koablog 改為 vueblog
* 養成習慣 : 查詢語法的最新版本 (桑莫)
* 在 html  寫註解     使用  "<!--"  做註解用途

```
      <!-- 使用 great 會彈出兩個視窗 , 用 great() 則出現一個  !-->
```

=========================

2018.03.30

* 安裝 vue

```
PS D:\montana> npm i --g vue-cli
PS D:\montana> vue init webpack vueproject1
? Project name vueproject1
? Project description A Vue.js project
? Author
? Vue build standalone
? Install vue-router? Yes
? Use ESLint to lint your code? Yes
? Pick an ESLint preset Standard
? Set up unit tests Yes
? Pick a test runner karma
? Setup e2e tests with Nightwatch? Yes
? Should we run `npm install` for you after the project has been created? (recommended) npm


* 每次執行 vue 前執行

PS D:\montana> cd vueproject1
PS D:\montana\vueproject1> npm run dev

```


* 新程式完成後須修改 \src\router\index.js 才能找到相關的其他組件

```

import Vue from 'vue'
import Router from 'vue-router'
import HelloWorld from '@/components/HelloWorld'
import MyTest from '@/components/MyTest'

Vue.use(Router)

export default new Router({
  routes: [
    {
      path: '/',
      name: 'HelloWorld',
      component: HelloWorld
    },
    {
      path: '/MyTest',
      name: 'MyTest',
      component: MyTest
    }
  ]
})

``` 

* 修改 vue 完成後存檔時自動執行 compile , 有錯誤必須修正直到沒有錯誤訊息
* 測試 vue 置於 \components (與 HelloWorld.vue 相同)
* 配合測試需開啟新網頁 http://localhost:8080/#/MyTest     (MyTest.vue  為測試程式檔名)
* 檔案名稱最好以駝峰式大小寫安排

* 以菜鳥教程先練習 ; 再看 vue.js 官網 https://cn.vuejs.org/v2/guide/   (2.X 版)
* Server 端為 koa  ; 瀏覽器端為 vue