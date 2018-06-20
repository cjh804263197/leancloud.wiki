#### IN操作
```
// ---------------------------- // 第一种：使用 containedIn //
var query = new AV.Query('Todo');
query.containedIn('name',['范冰冰','刘亦菲']);
query.equalTo('gender','女');
query.find().then(function (results){ // 记录数量 
console.log("containedIn:", results.length);
}, function (error) {
// 输出错误 console.log(error);
});
```
