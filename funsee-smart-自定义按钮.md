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
    click: 'functionName' --> 该方法通过smart({functionName: () => {}}) 注入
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
    click: 'functionName' --> 该方法通过smart({functionName: () => {}}) 注入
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
   click: 'functionName' --> 该方法通过smart({functionName: () => {}}) 注入
  }],
}
```