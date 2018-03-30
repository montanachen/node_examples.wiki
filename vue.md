2018.03.30

Q1 : 菜鳥教程 vue.js 條件語句 else-if 範例修改失敗 , N 無法顯示 ??  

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


Q2 : object 的 k & V 如何對應 ?  (顯示結果最前面的黑點有意義 ?)

```
    <li v-for="(v, k) in object">
    {{ k }} : {{ v }}
    </li>
  </ul>
</div>
​
<script>
new Vue({
  el: '#app',
  data: {
    object: {
      name: '菜鸟教程',
      url: 'http://www.runoob.com',
      slogan: '学的不仅是技术，更是梦想！'

```