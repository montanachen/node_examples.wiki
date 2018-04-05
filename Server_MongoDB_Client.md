# 2018.04.05



blogServer.js 有下列 router 可對應由 client 傳過來的訊息

.get('/post/list', postsList)

.post('/post', postAdd)

新增一筆紀錄時 , client 在 createPost (post) 以 axios.post(`http://localhost:3000/post`) 送出網址  

所以 server 端對應執行 postAdd 函數

在 mounted (當網頁更新後 )裡有另一個以 axios.get(`http://localhost:3000/post/list`) 送出網址

故在 server 端對應出 postsList 函數

-----------

Server (koa) & Client (vue)

vue-koablog/src/components/*.vue  (vue for Client)
vue-koablog/server/blogServer.js  
vue-koablog/server/lib/model.js    (相關 M 的操作函數)

blog.vue 有新增的 mounted 函數 ; 當**網頁更新後**會執行此函數
model.js 內含 axios.get 指令 , 由 server 取得 response.data

-----------
* vue-project1 與 vue-blog 內容相同 , 程式執行的結果僅存在於記憶體
* vue-koablog 程式執行的結果僅存在於資料庫