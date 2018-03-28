2018.03.28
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


