(2018.04.04)

https://github.com/berwin/Blog/issues/8    
https://github.com/kaola-fed/blog/issues/185
https://dotblogs.com.tw/explooosion/2017/06/05/221119

* 2018.04.03 

koa examples DownLoad from https://github.com/koajs/examples

在 Visual Studio Code 下執行 git clone https://github.com/koajs/examples.git




* 2018.03.28  有關 koa  router 的參考資料
https://gaianote.github.io/2017/04/24/koa2%E5%AD%A6%E4%B9%A0%E7%B3%BB%E5%88%97%E6%95%99%E7%A8%8B3_%E8%B7%AF%E7%94%B1%E4%B8%8Ekoa-router/



* 2018.03.28
檔案: MyKoa.js

回呼函數變數的傳遞

```js
var app = {
  ctx: { port: 3000, name: 'myapp' },
  jobList: []
}

app.use = function (job) {
  app.jobList.push(job)
}

app.run = function () {
  for (let job of app.jobList) {
    job(app.ctx) // 1. showCtx(app.ctx)  2. hello(app.ctx)
  }
}

function showCtx(ctx) {
  console.log('%j', ctx)
}

function hello(ctx) {
  console.log('hello!')
}

app.use(showCtx)
app.use(hello)

app.run()

```

執行結果

```js
$ node myKoa
{"port":3000,"name":"myapp"}
hello!
```





2018.03.26

* Start Setup require files

PS D:\montana> cd koablog

PS D:\montana\koablog> dir

PS D:\montana\koablog> npm init

PS D:\montana\koablog> npm install koa --save

PS D:\montana\koablog> npm i koa-logger koa-router koa-body --save

PS D:\montana\koablog>


