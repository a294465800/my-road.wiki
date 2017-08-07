### 1. 功能
#### 视觉
* 该应用程序应该显示
    * 一个按名称列出的猫列表
    * 一块用于显示所选的猫的区域
    * 一个管理员按钮
    * 一个管理员区域，包含用于更改猫的名称、url 和点击数（默认已隐藏）的输入
* 在猫显示区域，应该会显示以下内容
    * 猫的名称
    * 猫的图片
    * 显示点击数的文本
* 布局的细节无关紧要，因此可以按照你喜欢的方式设置样式。
#### 互动
* 点击列表中的猫名称时，猫显示区域应该更新以显示所选的猫的数据。
* 猫区域内的点击数应该对每只猫具有唯一性，并且应该在点击猫的图片时增加。
* 单击管理员按钮时，管理员区域应该显示，并包含已针对当前选定的猫填写的输入。
* 按下管理员区域的取消按钮时，管理员区域会消失。
* 按下管理员区域中的保存按钮时，当前选定的猫的值将更新为管理员区域中的值，且管理员区域会消失。

### 2. 源码
> HTML
```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>点击猫咪5</title>
    <style>
        .container {
            width: 100%;
            padding-left: 15px;
            padding-right: 15px;
            box-sizing: border-box;
        }

        .container:after {
            content: '';
            display: block;
            clear: both;
            overflow: hidden;
        }

        .list {
            width: 10%;
            float: left;
            padding-top: 50px;
        }

        .list ul {
            list-style: none;
            margin: 0;
            padding: 0;
        }

        .list ul li {
            background-color: #eee;
            padding: 5px;
            text-align: center;
        }

        .list ul li:hover {
            background-color: #ccc;
            cursor: pointer;
        }

        .cat {
            width: 90%;
            float: right;
            text-align: center;
        }

        .cat img {
            width: 70%;
        }

        #admin {
            width: 100%;
            padding: 5px 0;
            background-color: #eee;
            font-size: 16px;
            cursor: pointer;
        }

        .button button {
            display: inline-block;
            margin: 0 10px;
            background-color: #eee;
            padding: 5px 10px;
            cursor: pointer;
        }
        .button button:focus {
            outline: none;
        }
        #admin_cat {
            padding-top: 50px;
            padding-left: 20%;
            padding-right: 20%;
            box-sizing: border-box;
        }
        .form-group {
            width: 100%;
            margin: 10px 0 30px;
        }
        .form-group label,.form-group input {
            width: 100%;
            display: block;
            text-align: left;
        }
        .form-group input {
            padding: 10px;
            box-sizing: border-box;
            border-radius: 4px;
        }
    </style>
</head>

<body>
    <div class="container">
        <div class="list" id="cat_list">
            <ul></ul>
            <button id="admin">管理员</button>
        </div>
        <div class="cat" id="cat">
            <p></p>
            <img src="" alt="猫咪">
            <p>点击了<span>0</span>次</p>
        </div>
        <div class="cat" id="admin_cat">
            <div class="form-group">
                <label for="cat_name">猫名字：</label>
                <input type="text" id="cat_name">
            </div>
            <div class="form-group">
                <label for="cat_url">链接：</label>
                <input type="text" id="cat_url">
            </div>
            <div class="button">
                <button id="cat_cancel">取消</button>
                <button id="cat_add">新增</button>
                <button id="cat_confirm">确定</button>
            </div>
        </div>
    </div>
<script src="js/5.js"></script>
</body>

</html>
```
> JavaScript
```javascript
window.onload = function () {

    //Model
    var data = {
        current_cat: null,
        cats: [
            {
                cat_name: '小猪',
                cat_url: 'https://lh3.ggpht.com/nlI91wYNCrjjNy5f-S3CmVehIBM4cprx-JFWOztLk7vFlhYuFR6YnxcT446AvxYg4Ab7M1Fy0twaOCWYcUk=s0#w=640&h=426',
                count: 0
            },
            {
                cat_name: '小白',
                cat_url: 'https://lh3.ggpht.com/kixazxoJ2ufl3ACj2I85Xsy-Rfog97BM75ZiLaX02KgeYramAEqlEHqPC3rKqdQj4C1VFnXXryadFs1J9A=s0#w=640&h=496',
                count: 0
            },
            {
                cat_name: '小黑',
                cat_url: 'https://lh5.ggpht.com/LfjkdmOKkGLvCt-VuRlWGjAjXqTBrPjRsokTNKBtCh8IFPRetGaXIpTQGE2e7ZCUaG2azKNkz38KkbM_emA=s0#w=640&h=45',
                count: 0
            },
            {
                cat_name: '小喵',
                cat_url: 'http://d2r4esoini6f0l.cloudfront.net/images/content/pictures/18214/content_womany_Cute_Cats_cats_33440930_1280_800_1410542878-19856-1650.jpg',
                count: 0
            },
            {
                cat_name: '小森',
                cat_url: 'https://i.ytimg.com/vi/ZGrQ1KDlNlE/maxresdefault.jpg',
                count: 0
            }
        ],
        view: {
            cat: true,
            admin_cat: false
        }
    }

    //中间件
    var octopus = {
        init: function () {
            //初始化当前猫咪
            data.current_cat = 0
            view.init()
        },

        //获取当前视图显示情况
        getView: function () {
            return data.view
        },

        //设置视图（猫咪？管理员？）
        setView: function (view) {
            data.view = view
        },

        //获取猫咪列表
        getCats: function () {
            return data.cats
        },

        //新增猫咪
        addCats: function (newCat) {
            data.cats.push(newCat)
        },

        //获取当前猫咪
        getCurrentCat: function () {
            return data.cats[data.current_cat]
        },

        //更换当前猫咪
        setCurrentCat: function (index) {
            data.current_cat = index
        },

        //统计当前猫咪点击次数
        setCurrentCatCount: function (count) {
            data.cats[data.current_cat].count = count
        },

        //修改当前猫咪数据（名字、地址）
        setCurrentCatData: function (cat_name, cat_url) {
            data.cats[data.current_cat].cat_name = cat_name
            data.cats[data.current_cat].cat_url = cat_url
        }
    }

    //视图
    var view = {
        //视图初始化，显示第一只猫视图
        init: function () {
            this.cat = document.getElementById('cat')
            this.cat_html = this.cat.innerHTML
            this.admin_cat = document.getElementById('admin_cat')
            this.admin_cat_html = this.admin_cat.innerHTML
            this.cat_list = document.getElementById('cat_list').getElementsByTagName('ul')[0]
            var admin = document.getElementById('admin')
            admin.addEventListener('click', view.showAdmin, true)
            this.createCatList()
            this.render()
        },

        //显示管理员视图
        showAdmin: function () {
            var show = {
                cat: false,
                admin_cat: true
            }
            octopus.setView(show)
            view.render()
        },

        //显示猫视图
        showCat: function () {
            var show = {
                cat: true,
                admin_cat: false
            }
            octopus.setView(show)
            view.render()
        },

        //创建左侧猫列表
        createCatList: function () {
            var cats = octopus.getCats()
            this.cat_list.innerHTML = ''
            for (var i = 0; i < cats.length; i++) {
                var li = document.createElement('li')
                li.innerHTML = cats[i].cat_name
                li.onclick = (function (index) {
                    return function () {
                        octopus.setCurrentCat(index)
                        view.render()
                    }
                })(i)
                this.cat_list.appendChild(li)
            }
        },

        //创建猫图片视图（标题、图片、点击次数）
        creatCatView: function (bool) {
            if (!bool) {
                this.cat.innerHTML = ''
                return false
            }
            this.cat.innerHTML = this.cat_html
            var oP = this.cat.getElementsByTagName('p')[0],
                oImg = this.cat.getElementsByTagName('img')[0],
                oSpan = this.cat.getElementsByTagName('span')[0],
                current_cat = octopus.getCurrentCat()

            oP.innerHTML = current_cat.cat_name
            oImg.src = current_cat.cat_url
            oSpan.innerHTML = current_cat.count
            oImg.onclick = function () {
                octopus.setCurrentCatCount(++current_cat.count)
                view.render()
            }
        },

        //创建管理员视图
        creatAdminCatView: function (bool) {
            if (!bool) {
                this.admin_cat.innerHTML = ''
                return false
            }

            this.admin_cat.innerHTML = this.admin_cat_html
            var cat_name = document.getElementById('cat_name'),
                cat_url = document.getElementById('cat_url'),
                cat_cancel = document.getElementById('cat_cancel'),
                cat_add = document.getElementById('cat_add'),
                cat_confirm = document.getElementById('cat_confirm'),
                current_cat = octopus.getCurrentCat()

            cat_name.value = current_cat.cat_name
            cat_url.value = current_cat.cat_url

            //管理员取消
            cat_cancel.addEventListener('click', function () {
                view.showCat()
            }, true)

            //管理员确认修改猫咪
            cat_confirm.addEventListener('click', function () {
                if (!cat_name.value || !cat_url.value) {
                    alert('信息不能为空！')
                    return false
                }
                octopus.setCurrentCatData(cat_name.value, cat_url.value)
                view.createCatList()
                view.showCat()
            }, true)

            //管理员新增猫咪
            cat_add.addEventListener('click', function () {
                if (!cat_name.value || !cat_url.value) {
                    alert('信息不能为空！')
                    return false
                }
                var newCat = {
                    cat_name: cat_name.value,
                    cat_url: cat_url.value,
                    count: 0
                }
                octopus.addCats(newCat)
                view.createCatList()
                view.showCat()
            }, true)
        },

        //渲染
        render: function () {
            var view = octopus.getView()
            this.creatCatView(view.cat)
            this.creatAdminCatView(view.admin_cat)
        }
    }

    //初始化
    octopus.init()
}
```

### 3. 收获
> 作为练手的初级项目，在这过程中，收获最大的是两点：
1. 学会了更为整洁、规范的js代码编写结构
2. 对MOV原理有了突破性的理解，明白了模板引擎的一些工作原理，对自我提升十分大