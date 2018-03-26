# MongoDB

## 安裝
* npm install mongodb --save
* https://www.mongodb.com/download-center?jmp=nav#community


## 執行

```
PS D:\montana> mongod
PS D:\montana> mkdir db
PS D:\montana> mongod --dbpath db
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


## 操作
* http://mongodb.github.io/node-mongodb-native/3.0/quick-start/quick-start/

* https://docs.mongodb.com/manual/tutorial/insert-documents/