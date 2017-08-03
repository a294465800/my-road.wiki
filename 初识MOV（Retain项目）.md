#### 1. 功能
> 有一个输入框，每次输入确定后，新增一条note，保存在localStorage。

#### 2. 源码
> HTML
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Udacity Retain</title>
    <link rel="stylesheet" href="css/retain.css">
</head>
<body>
    <form id="new-note-form" class="new-note-form">
        <input id="new-note-content" class="new-note-content">
    </form>
    <ul id="notes" class="notes"></ul>

    <script src="http://ajax.googleapis.com/ajax/libs/jquery/1.11.1/jquery.min.js"></script>
    <script src="js/retain.js"></script>
</body>
</html>
```
> JavaScript
```javascript
$(function(){

    var model = {
        init: function() {

            //获取本地存储数据，若没有，则新建
            if (!localStorage.notes) {
                localStorage.notes = JSON.stringify([]);
            }
        },
        add: function(obj) {
            var data = JSON.parse(localStorage.notes);
            data.push(obj);
            localStorage.notes = JSON.stringify(data);
        },

        //获取所有本地存储的notes
        getAllNotes: function() {
            return JSON.parse(localStorage.notes);
        }
    };


    var octopus = {
        addNewNote: function(noteStr) {
            model.add({
                content: noteStr
            });
            view.render();
        },

        getNotes: function() {
            return model.getAllNotes();
        },

        init: function() {
            model.init();
            view.init();
        }
    };


    var view = {
        //视图初始化
        init: function() {
            this.noteList = $('#notes');
            var newNoteForm = $('#new-note-form');
            var newNoteContent = $('#new-note-content');

            //表单提交后触发
            newNoteForm.submit(function(e){
                octopus.addNewNote(newNoteContent.val());
                newNoteContent.val('');
                //阻止默认提交跳转
                e.preventDefault();
            });
            view.render();
        },
        render: function(){
            var htmlStr = '';
            //拼接
            octopus.getNotes().forEach(function(note){
                htmlStr += '<li class="note">'+
                        note.content +
                    '</li>';
            });
            this.noteList.html( htmlStr );
        }
    };

    octopus.init();
});
```
> 这里有个新的知识点，使用本地存储数据，来使得数据不会被刷新而重置。