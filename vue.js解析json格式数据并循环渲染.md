## Vue.js 解析json格式数据并循环渲染

### 1. json格式（键值对）

例如：

```json
{
    "firstName": "Json",
	"lastName":"McLaughlin"
}
```

下面这个是people是键，里面的数组是值。

```json
{
	"people":[     
		{
			"firstName": "Brett",     
			"lastName":"McLaughlin" 
		},     
		{       
			"firstName":"Jason",
			"lastName":"Hunter"
		}
	]
}
```

### 2. vue.js 循环渲染

推荐阅读：[http://www.runoob.com/vue2/vue-loop.html](http://www.runoob.com/vue2/vue-loop.html)

参考其中的一个例子：[]()

```html
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<title>Vue 测试实例 - 菜鸟教程(runoob.com)</title>
<script src="https://cdn.staticfile.org/vue/2.2.2/vue.min.js"></script>
</head>
<body>
<div id="app">
  <ul>
    <template v-for="site in sites">
      <li>{{ site.name }}</li>
      <li>--------------</li>
    </template>
  </ul>
</div>

<script>
new Vue({
  el: '#app',
  data: {
    sites: [
      { name: 'Runoob' },
      { name: 'Google' },
      { name: 'Taobao' }
    ]
  }
})
</script>
</body>
</html>
```

说明：其中js的data部分就是一个json格式的数据，里面的值是一个数组。这个循环就是根据site in sites而循环遍历整个数据，然后每次读取一个site.name，都会渲染出两个 \<li> 标签。



