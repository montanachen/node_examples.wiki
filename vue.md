2018.03.30
菜鳥教程 vue.js 條件語句 else-if 範例修改失敗 , N 無法顯示 ??  

```
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<title>Vue 测试实例 - 菜鸟教程(runoob.com)</title>
<script src="https://cdn.bootcss.com/vue/2.2.2/vue.min.js"></script>
</head>
<body>
<div id="app">
	    <div v-html="N"></div>

	<div v-if="N > 0.5">
		{{N}} 大於 0.5
	</div>
	<div v-else>
		{{N}} 不大於 0.5
	</div>
</div>
	
<script>
new Vue({
  el: '#app'
	data:{
       N:Math.random()
    }
})
</script>
</body>
</html>
```