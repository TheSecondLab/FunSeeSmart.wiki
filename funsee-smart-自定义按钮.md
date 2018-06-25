# funsee-smart自定义按钮的实现方式
## 在CRUD组件中,有3个区域可扩展自定义按钮。
## 1、查询区域的Search/Clear类型的按钮。
```
schema配置:
querySchema: {
  buttons: [{
    text: '查询',
    type: 'primary',
    click: 'smartQuery',
    width: '4'
  }, {
    text: '清除',
    isReset: true,
    width: '4'
  }, {
    text: '测试',
    type: 'primary, --> antd组件button类型都可支持
    click: 'functionName' --> 该方法通过smart({functionName: (props) => {}}) 注入
  }]
}

```
## 2、表格顶部toolbar类型的按钮。
```
schema配置:
tableSchema: {
  toolbarButtons: [{
    text: '新增',
    type: 'primary',
    click: 'smartAdd'
  }, {
    text: 'toolBarTest',
    type: 'primary',
    click: 'functionName' --> 该方法通过smart({functionName: (props) => {}}) 注入
  }],
}

```
## 3、表格内部operation类型的按钮。
```
schema配置:
tableSchema: {
  optionButtons: [{
    text: '查看',
    click: 'smartView'
  }, {
    text: '编辑',
    click: 'smartEdit'
  }, {
    text: '复制',
    click: 'smartCopy' 
  }, {
    text: '删除',
    click: 'smartDelete' 
  }, {
    text: 'operationTest',
   click: 'functionName' --> 该方法通过smart({functionName: (props, record, primaryKey) => {}}) 注入
  }],
}
```

## 所有自定义方法的第一个参数 props 常用属性介绍
```
{
  dispatch, --> 通过connect注入,用于发送 Redux Action
  history, --> 路由信息,常用history.push完成页面跳转
  match, --> 路由匹配信息,常用到match.params中的路由参数
  moduleData, --> 当前模块的table数据
  mode, --> 当前模块的编辑状态
  editData, --> 当前处于编辑状态的数据
  queryObj, --> 当前模块的查询条件 
  smart***, --> 默认注入的smart系列方法
}
```