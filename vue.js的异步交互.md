## Vue.js 的异步交互(Ajax)

### 1. Ajax

> Ajax = Asynchronous JavaScript and XML（异步的 JavaScript 和 XML）。
>
> Ajax 不是新的编程语言，而是一种使用现有标准的新方法。
>
> Ajax 最大的优点是在不重新加载整个页面的情况下，可以与服务器交换数据并更新部分网页内容。
>
> Ajax 不需要任何浏览器插件，但需要用户允许JavaScript在浏览器上执行。

简单来说，可以理解为“在当前页面不跳转的条件下，进行数据交互。”

### 2. Vue.js实现Ajax的简单例子

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
    <title>Vue 测试实例 - 菜鸟教程(runoob.com)</title>
    <script src="https://cdn.staticfile.org/vue/2.4.2/vue.min.js"></script>
    <script src="https://cdn.staticfile.org/vue-resource/1.5.1/vue-resource.min.js"></script>
</head>
<body>
<div id="box">
    <input type="button" @click="get()" value="点我异步获取数据(Get)">
</div>
<script type = "text/javascript">
    window.onload = function(){
        var vm = new Vue({
            el:'#box',
            data:{

            },
            methods:{
                get:function(){
                    var url = "http://yan.nat300.top/movie/index";
                    //发送get请求
                    this.$http.get(url).then(function(res){
                        console.log(res.body);
                        alert(res.body.msg);
                    },function(){
                        console.log('请求失败处理');
                    });
                }
            }
        });
    }
</script>
</body>
</html>
```

请求结果：弹出一个对话框，显示"success"

查看浏览器控制台，可以看到输出一个从后台拿到的数据了。

其中res是get请求后返回的数据，res.body是只数据本身，也就是从后台拿到的所有数据。

而res.body.msg就是这个json格式数据中的键"msg"对应的数据。

可以通过这种方式从后台拿到数据，然后进行渲染。

