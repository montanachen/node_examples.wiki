# 2018.04.04 
常用的 MongoDB 操作命令可參考 

https://www.linuxprobe.com/mongodb-cmd.html
http://dog0416.blogspot.tw/2015/08/databasemongodb-1-crud-operation-1.html



## MongoDB

## 安裝
* https://www.mongodb.com/download-center?jmp=nav#community
* npm install mongodb --save    ( driver for node )


## 執行

server side (powershell 1)

```
PS D:\montana> mongod
PS D:\montana> mkdir db
PS D:\montana> mongod --dbpath db
```

server side (powershell 2)

```

PS D:\vue\montana> mongo mytest
> db.user.find()

> show dbs
admin   0.000GB
config  0.000GB
local   0.000GB
mytest  0.000GB
> mongo mytest
2018-03-26T16:29:48.440+0800 E QUERY    [thread1] SyntaxError: missing ; before statement @(shell):1:6
> db.user.find()
{ "_id" : ObjectId("5ab85c87ea0002467ce2023f"), "name" : "ccc", "password" : "123" }
{ "_id" : ObjectId("5ab85dfcea0002467ce20240"), "name" : "aaac", "password" : "1232323" }
>
```


client side (powershell 3)
```
PS D:\montana\koablog> node app.js
```

瀏覽器輸入 http://localhost:3000/ 開啟網頁


底下這些不知到在寫甚麼???
```
client  side
Windows PowerShell
著作權 (C) Microsoft Corporation. 著作權所有，並保留一切權利。

PS D:\montana> mongod --dbpath=/db
2018-03-26T00:58:35.738-0700 I CONTROL  [initandlisten] MongoDB starting : pid=3552 port=27017 dbpath=/db 64-bit host=DESKTOP-QOC5V2F
2018-03-26T00:58:35.738-0700 I CONTROL  [initandlisten] targetMinOS: Windows 7/Windows Server 2008 R2
2018-03-26T00:58:35.738-0700 I CONTROL  [initandlisten] db version v3.6.3
2018-03-26T00:58:35.738-0700 I CONTROL  [initandlisten] git version: 9586e557d54ef70f9ca4b43c26892cd55257e1a5
2018-03-26T00:58:35.738-0700 I CONTROL  [initandlisten] OpenSSL version: OpenSSL 1.0.1u-fips  22 Sep 2016
2018-03-26T00:58:35.739-0700 I CONTROL  [initandlisten] allocator: tcmalloc
2018-03-26T00:58:35.739-0700 I CONTROL  [initandlisten] modules: none
2018-03-26T00:58:35.739-0700 I CONTROL  [initandlisten] build environment:
2018-03-26T00:58:35.739-0700 I CONTROL  [initandlisten]     distmod: 2008plus-ssl
2018-03-26T00:58:35.739-0700 I CONTROL  [initandlisten]     distarch: x86_64
2018-03-26T00:58:35.739-0700 I CONTROL  [initandlisten]     target_arch: x86_64
2018-03-26T00:58:35.740-0700 I CONTROL  [initandlisten] options: { storage: { dbPath: "/db" } }
2018-03-26T00:58:35.740-0700 I STORAGE  [initandlisten] exception in initAndListen: NonExistentPath: Data directory /db not found., terminating
2018-03-26T00:58:35.740-0700 I CONTROL  [initandlisten] now exiting
2018-03-26T00:58:35.741-0700 I CONTROL  [initandlisten] shutting down with code:100
PS D:\montana> mongo mytest
MongoDB shell version v3.6.3
connecting to: mongodb://127.0.0.1:27017/mytest
MongoDB server version: 3.6.3
Server has startup warnings:
2018-03-25T23:18:45.300-0700 I CONTROL  [initandlisten]
2018-03-25T23:18:45.300-0700 I CONTROL  [initandlisten] ** WARNING: Access control is not enabled for the database.
2018-03-25T23:18:45.301-0700 I CONTROL  [initandlisten] **          Read and write access to data and configuration is unrestricted.
2018-03-25T23:18:45.301-0700 I CONTROL  [initandlisten]
2018-03-25T23:18:45.301-0700 I CONTROL  [initandlisten] ** WARNING: This server is bound to localhost.
2018-03-25T23:18:45.301-0700 I CONTROL  [initandlisten] **          Remote systems will be unable to connect to this server.
2018-03-25T23:18:45.302-0700 I CONTROL  [initandlisten] **          Start the server with --bind_ip <address> to specify which IP
2018-03-25T23:18:45.302-0700 I CONTROL  [initandlisten] **          addresses it should serve responses from, or with --bind_ip_all to
2018-03-25T23:18:45.302-0700 I CONTROL  [initandlisten] **          bind to all interfaces. If this behavior is desired, start the
2018-03-25T23:18:45.302-0700 I CONTROL  [initandlisten] **          server with --bind_ip 127.0.0.1 to disable this warning.
2018-03-25T23:18:45.303-0700 I CONTROL  [initandlisten]
2018-03-25T23:18:45.303-0700 I CONTROL  [initandlisten]
2018-03-25T23:18:45.304-0700 I CONTROL  [initandlisten] ** WARNING: The file system cache of this machine is configured to be greater than 40% of the total memory. This can lead to increased memory pressure and poor performance.
2018-03-25T23:18:45.304-0700 I CONTROL  [initandlisten] See http://dochub.mongodb.org/core/wt-windows-system-file-cache
2018-03-25T23:18:45.304-0700 I CONTROL  [initandlisten]
> db.user.find()
{ "_id" : ObjectId("5ab85c87ea0002467ce2023f"), "name" : "ccc", "password" : "123" }
{ "_id" : ObjectId("5ab85dfcea0002467ce20240"), "name" : "aaac", "password" : "1232323" }
> db.documents.find()
{ "_id" : ObjectId("5ab8616981a2681700ad7548"), "a" : 1 }
{ "_id" : ObjectId("5ab8616981a2681700ad7549"), "a" : 2 }
{ "_id" : ObjectId("5ab8616981a2681700ad754a"), "a" : 3 }
{ "_id" : ObjectId("5ab8630e1236b91d004280b9"), "a" : 1 }
{ "_id" : ObjectId("5ab8630e1236b91d004280ba"), "a" : 2 }
{ "_id" : ObjectId("5ab8630e1236b91d004280bb"), "a" : 3 }
{ "_id" : ObjectId("5ab865338c9ee11364d712ea"), "a" : 1 }
{ "_id" : ObjectId("5ab865338c9ee11364d712eb"), "a" : 2 }
{ "_id" : ObjectId("5ab865338c9ee11364d712ec"), "a" : 3 }

```


```
Windows PowerShell
著作權 (C) Microsoft Corporation. 著作權所有，並保留一切權利。

PS D:\montana> dir


    目錄: D:\montana


Mode                LastWriteTime         Length Name
----                -------------         ------ ----
d-----      2018/3/26  上午 10:28                db
d-----      2018/3/26  上午 10:05                js
d-----      2018/3/24  上午 06:14                node_modules
-a----      2018/3/24  上午 06:14          17581 package-lock.json
-a----      2018/3/26  上午 09:07           3380 備忘錄.rtf


PS D:\montana> cd js
PS D:\montana\js> dir


    目錄: D:\montana\js


Mode                LastWriteTime         Length Name
----                -------------         ------ ----
d-----      2018/3/24  上午 10:24                examples
d-----      2018/3/24  上午 10:09                koa1
d-----      2018/3/26  上午 10:08                mongodb_examples
d-----      2018/3/26  上午 09:29                node-mongodb-native
-a----      2018/3/23  下午 09:08             21 hello.js


PS D:\montana\js> .\mongodb_examples\
.\mongodb_examples\ : 無法辨識 '.\mongodb_examples\' 詞彙是否為 Cmdlet、函數、指令檔或可執行程式的
名稱。請檢查名稱拼字是否正確，如果包含路徑的話，請確認路徑是否正確，然後再試一次。
位於 線路:1 字元:1
+ .\mongodb_examples\
+ ~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : ObjectNotFound: (.\mongodb_examples\:String) [], CommandNotFoundExce
   ption
    + FullyQualifiedErrorId : CommandNotFoundException

PS D:\montana\js> dir


    目錄: D:\montana\js


Mode                LastWriteTime         Length Name
----                -------------         ------ ----
d-----      2018/3/24  上午 10:24                examples
d-----      2018/3/24  上午 10:09                koa1
d-----      2018/3/26  上午 10:08                mongodb_examples
d-----      2018/3/26  上午 09:29                node-mongodb-native
-a----      2018/3/23  下午 09:08             21 hello.js


PS D:\montana\js> cd .\mongodb_examples\
PS D:\montana\js\mongodb_examples> dir


    目錄: D:\montana\js\mongodb_examples


Mode                LastWriteTime         Length Name
----                -------------         ------ ----
d-----      2018/3/26  上午 10:08                node_modules
-a----      2018/3/26  上午 10:08           1803 package-lock.json
-a----      2018/3/26  上午 10:08            266 package.json


PS D:\montana\js\mongodb_examples> history

  Id CommandLine
  -- -----------
   1 dir
   2 cd js
   3 dir
   4 .\mongodb_examples\
   5 dir
   6 cd .\mongodb_examples\
   7 dir


PS D:\montana\js\mongodb_examples> history

  Id CommandLine
  -- -----------
   1 dir
   2 cd js
   3 dir
   4 .\mongodb_examples\
   5 dir
   6 cd .\mongodb_examples\
   7 dir
   8 history


PS D:\montana\js\mongodb_examples> dir


    目錄: D:\montana\js\mongodb_examples


Mode                LastWriteTime         Length Name
----                -------------         ------ ----
d-----      2018/3/26  上午 10:08                node_modules
-a----      2018/3/26  上午 10:08           1803 package-lock.json
-a----      2018/3/26  上午 10:08            266 package.json
-a----      2018/3/26  上午 10:49            441 test01.js


PS D:\montana\js\mongodb_examples> node test01
Connected successfully to server
PS D:\montana\js\mongodb_examples> node test01
Connected successfully to server
Inserted 3 documents into the collection
PS D:\montana\js\mongodb_examples> node test01
D:\montana\js\mongodb_examples\test01.js:55
});
  ^

SyntaxError: Unexpected end of input
    at new Script (vm.js:51:7)
    at createScript (vm.js:136:10)
    at Object.runInThisContext (vm.js:197:10)
    at Module._compile (module.js:613:28)
    at Object.Module._extensions..js (module.js:660:10)
    at Module.load (module.js:561:32)
    at tryModuleLoad (module.js:501:12)
    at Function.Module._load (module.js:493:3)
    at Function.Module.runMain (module.js:690:10)
    at startup (bootstrap_node.js:194:16)
PS D:\montana\js\mongodb_examples> node test01
Connected successfully to server
Inserted 3 documents into the collection
Found the following records
[ { _id: 5ab8616981a2681700ad7548, a: 1 },
  { _id: 5ab8616981a2681700ad7549, a: 2 },
  { _id: 5ab8616981a2681700ad754a, a: 3 },
  { _id: 5ab8630e1236b91d004280b9, a: 1 },
  { _id: 5ab8630e1236b91d004280ba, a: 2 },
  { _id: 5ab8630e1236b91d004280bb, a: 3 } ]
PS D:\montana\js\mongodb_examples> node asynctest01
module.js:545
    throw err;
    ^

Error: Cannot find module 'D:\montana\js\mongodb_examples\asynctest01'
    at Function.Module._resolveFilename (module.js:543:15)
    at Function.Module._load (module.js:470:25)
    at Function.Module.runMain (module.js:690:10)
    at startup (bootstrap_node.js:194:16)
    at bootstrap_node.js:666:3
PS D:\montana\js\mongodb_examples> node async_test01
Connected successfully to server
Inserted 3 documents into the collection
Found the following records
[ { _id: 5ab8616981a2681700ad7548, a: 1 },
  { _id: 5ab8616981a2681700ad7549, a: 2 },
  { _id: 5ab8616981a2681700ad754a, a: 3 },
  { _id: 5ab8630e1236b91d004280b9, a: 1 },
  { _id: 5ab8630e1236b91d004280ba, a: 2 },
  { _id: 5ab8630e1236b91d004280bb, a: 3 },
  { _id: 5ab865338c9ee11364d712ea, a: 1 },
  { _id: 5ab865338c9ee11364d712eb, a: 2 },
  { _id: 5ab865338c9ee11364d712ec, a: 3 } ]
PS D:\montana\js\mongodb_examples>
```



## 程式
* 2018.03.27  mongodb 的 id 為16進位的隨機碼 , 使用時須經過轉換

```js
  const oId = new mongodb.ObjectID(id)
  const posts = await userTable.find({_id: oId}).toArray() // posts[id];
```

因只會有一筆符合 , 故再對 post[0] 做處理即可


## 操作
* http://mongodb.github.io/node-mongodb-native/3.0/quick-start/quick-start/

* https://docs.mongodb.com/manual/tutorial/insert-documents/

* https://docs.mongodb.com/manual/mongo/
**      mongodb manual operaton**