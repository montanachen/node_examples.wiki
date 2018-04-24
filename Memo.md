# 2018.04.25

有使用 database 的網誌系統 ( vue_koablog ) 操作程序

* 1. powershell 1 開啟資料庫
```
PS D:\montana> mongod --dbpath db
```

* 2. powershell 2 啟動 server
```
PS D:\montana> cd vue-koablog
PS D:\montana\vue-koablog> cd server
PS D:\montana\vue-koablog\server> node blogServer
http server started: http://localhost:3000
```
* 3. powershell 3 執行主程式
```
PS D:\montana> cd vue-koablog
PS D:\montana\vue-koablog> npm run dev
```
* 4. powershell 4 開啟資料庫 , 確認資料表格是否正常運作
```
PS D:\montana> cd vue-koablog
PS D:\montana\vue-koablog> mongo koablog
> db.posts.find()
```
* 5. 使用瀏覽器 , 網址輸入 http://localhost:8080/#/Blog

# 2018.04.15

有使用 database 的網誌系統 ( vue_koablog )

* 1.下載專案

git clone https://github.com/ccckmit/montana.git

cd montana

* 2. 開新終端機切到 montana 執行 MongoDB 伺服器

cd vue-koablog

mkdir db

mongod --dbpath db

* 3. 開新終端機執行 web 伺服器

cd vue-koablog

cd server

npm i

npm i --only=dev

node blogServer

* 4. 開新終端機執行 npm run dev 進行前端開發

cd vue-koablog

npm i

npm i --only=dev

npm run dev

* 5. 然後觀看 http://localhost:8080/#/Blog




# 2018.04.14

在 Visual Studio Code 下指令執行
```
PS D:\montana> cd vue-blog
PS D:\montana\vue-blog> npm run dev
```
開啟瀏覽器輸入  http://localhost:8080/#/blog/  (終於出現正常的程式執行畫面 , 僅存於記憶體的版本)

----------
* mongodb 一度安裝失敗 , 安裝程序中 Install MongoDB Compass 要取消勾選 , 才能正確安裝完成
* 還要在系統路徑 PATH 當中加入 mongodb 資料夾 , 設定方法是在《控制台/系統及安全性/系統/進階系統設定/進階》 中選取環境變數，然後將 mongod 所在的路徑 (通常是 C:\Program Files\MongoDB\Server\3.6\bin )加入到《系統變數/PATH》中。
----------

 




# 2018.04.08

*Growth Hacking

*網誌平台 Medium   https://medium.com/

# 2018.04.05

0. install node.js

         https://nodejs.org/en/               (9.11.1)

1. install Visual Studio Code

       https://code.visualstudio.com/    (尚須下載 git )

2. install vue-cli

       npm i --global vue-cli                 (全域安裝 ; 只須改 mocha , 其他都 Y )

3. install  mongodb  (參考 mongodb 安裝)   [    mongodb-win32-x86_64-2008plus-ssl-3.6.3-signed.msi  ]
* https://www.mongodb.com/download-center?jmp=nav#community
* npm install mongodb --save    ( driver for node )

4. 
*   npm i koa 
*   npm i koa-logger
*   npm i koa-router
*   npm i koa-body
 
5. 
*   install DropBox 