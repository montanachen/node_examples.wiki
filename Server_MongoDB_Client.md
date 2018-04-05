# 2018.04.05

Server (koa) & Client (vue)

vue-koablog/src/components/*.vue  (vue for Client)
vue-koablog/server/blogServer.js  
vue-koablog/server/lib/model.js    (相關 M 的操作函數)

blog.vue 有新增的 mounted 函數 ; 當**網頁更新後**會執行此函數
model.js 內含 axios.get 指令 , 由 server 取得 response.data

-----------
* vue-project1 與 vue-blog 內容相同 , 程式執行的結果僅存在於記憶體
* vue-koablog 程式執行的結果僅存在於資料庫