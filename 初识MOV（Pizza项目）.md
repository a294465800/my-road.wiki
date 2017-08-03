### 一、何为MOV
> 程序员喜欢把一些功能需求分开，首先是View。View是用户看到以及与其互动的所有事物，包括DOM元素、输入元素、按钮和图片等等，基本是用户与应用之间的接口，用于提供应用数据和读取数据；Model就是存放这些数据的地方，包括服务器和来自用户的数据。View和Model需要连接起来，这里就需要第三方了：Octopus(章鱼，触手很多，就像LOL扎克新技能一样，把两个东西连起来)。Octopus在我们构建应用时，把非常需要的内容分开了，章鱼是一个将事物聚合到一起的角色，同时又使他们相互独立，可以随意修改而不至于影响到对方。目前有很多很多的，如MVC(Controller)、MVVM(View Model)、MVP(Presenter)、MV*(*...whatever...)，这些所有其实都是为了解决同一个问题：分离Model和View，在讨论他们之间的优缺点时，你需要先知道，他们本质上是同一个东西。

### 二、优达学城提供的源码
> 优达学城提供了一个[简单的MOV形式源码](https://github.com/udacity/ud989-pizzamvo)，接下来分析这个源码。
#### 1. 功能
> 该代码是实现一个添加Pizza的功能。有个添加按钮，点击就能添加一个Pizza；每个Pizza上又有一个删除按钮，点击后删除该Pizza。
#### 2. 源码阅读
> HTML
```html
<!doctype html>
<html>
    <head>
        <meta charset="utf-8">
        <title>Udacity Hut</title>
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <link rel="stylesheet" href="css/style.css">
    </head>
    <body>

    <!-- Pizza生成按钮 -->
    <div class="controls">
        <button class="add-pizza">Add Pizza</button>
    </div>

    <!-- Pizza生成列表 -->
    <ul class="pizza-list"></ul>

    <!-- Pizza生成模版 -->
    <script type="text/template" data-template="pizza">
        <li class="pizza" data-id="{{id}}">
            {{id}}
            <div class="pizza-controls">
                <a href="#" class="remove-pizza">X</a>
            </div>
        </li>
    </script>

    <script src="http://ajax.googleapis.com/ajax/libs/jquery/2.1.1/jquery.min.js"></script>
    <script src="js/app.js"></script>
    </body>
</html>
```
> Javascript
```javascript
//自执行函数
$(function() {

    //Model,存放的数据
    var data = {
        lastID: 0,
        pizzas: []
    };

    //章鱼
    var octopus = {
        //添加Pizza
        addPizza: function() {
            var thisID = ++data.lastID;

            data.pizzas.push({
                id: thisID,
                visible: true
            });
            view.render();
        },

        //移除Pizza
        removePizza: function(pizza) {
            var clickedPizza = data.pizzas[ pizza.id - 1 ];
            clickedPizza.visible = false;
            view.render();
        },

        //通过给每个Pizza添加一个visible属性来判断是否渲染该Pizza
        getVisiblePizzas: function() {
            var visiblePizzas = data.pizzas.filter(function(pizza) {
                return pizza.visible;
            });
            return visiblePizzas;
        },

        //初始化视图
        init: function() {
            view.init();
        }
    };


    var view = {
        //视图初始化
        init: function() {
            //为添加按钮添加事件
            var addPizzaBtn = $('.add-pizza');
            addPizzaBtn.click(function() {
                octopus.addPizza();
            });

            //确定渲染列表和渲染模版
            this.$pizzaList = $('.pizza-list');
            this.pizzaTemplate = $('script[data-template="pizza"]').html();

            //为生成的Pizza添加点击移除事件
            this.$pizzaList.on('click', '.remove-pizza', function(e) {
                var pizza = $(this).parents('.pizza').data();
                octopus.removePizza(pizza);
                return false;
            });
            
            //渲染
            this.render();
        },

        //渲染
        render: function() {
            // 缓存列表对象和模版
            var $pizzaList = this.$pizzaList,
                pizzaTemplate = this.pizzaTemplate;

            //每次渲染之前清空之前的Pizza，也就是说，每一次的点击或者删除，都是一次重新渲染的过程
            $pizzaList.html('');
            octopus.getVisiblePizzas().forEach(function(pizza) {
                //每个Pizza之间不同之处就是data,所以这里替换{{id}}就可以
                var thisTemplate = pizzaTemplate.replace(/{{id}}/g, pizza.id);
                $pizzaList.append(thisTemplate);
            });
        }
    };

    //元素节点生成后，初始化
    octopus.init();
}());

```
> 在上面的js代码中，第一次了解到这种分离的构建和渲染过程，每次的数据变更都是重新渲染，这里能否有针对的渲染？减少重复的渲染呢？我会去尝试下修改这代码。