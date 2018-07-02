# shema 作为funsee-smart快速创建页面的依据，可以理解为生成页面的配置文件。
例子:
```
module.exports = {
  querySchema: {
    fields:[
      ...
    ]
  },
  tableSchema: {
    primary: 'id',
    columns: [
      ...
    ]
  },
  editSchema: {
    fields: [
      ...
    ]
  }
}
```

## smart支持的所有字段类型都在FIELD_TYPE中定义
## 1、使用方式: 
```
npm install funsee-smart
import { FIELD_TYPE } from 'funsee-smart';
```
## 2、FIELD_TYPE字段类型介绍
```
1、FIELD_TYPE.SELECT  Ant 选择框字段类型
2、FIELD_TYPE.INPUT  Ant 文本框字段类型
3、FIELD_TYPE.TRANSFER  Ant 穿梭框组件字段类型
4、FIELD_TYPE.DATEPICKER  Ant 日期选择器字段类型
5、FIELD_TYPE.DATERANGE  Ant 多日期选择器字段类型
6、FIELD_TYPE.TEXTAREA  Ant 文本域字段类型
7、FIELD_TYPE.RADIO  Ant 单选框字段类型
8、FIELD_TYPE.GROUP smart自定义区域字段类型 内部通过children:[...]属性配置具体的Ant字段类型
```
## 3、schema字段常用属性介绍
```
{
 key: 字段名称
 label: 字段标签名
 placeholder: 默认提示
 initialValue: 默认值
 type: 字段类型
 visibility: 字段是否可见(boolean)
 disabled: 字段是否可编辑(boolean)
 columnCount: 指定每一行显示的字段数
 span: 指定字段所占的列数(number 1/2/3/4)
 
 showTime: DatePicker字段展示时间选项
 format: DatePicker类型字段指定日期格式

 options: Select类型字段option选项
 url: Select类型字段动态加载option的node端api
 formatter: Select字段类型(必选配置) (data) => formatted data. 配合url的Select类型字段必须要配置formatter方法,由于格式化 
            接口返回的数据后作为select的options选项。
 method: Select字段类型 post/get(可选配置,默认为post)用于指定url的请求类型
 param: Select字段类型 (可选配置, 默认为{})用于指定url的请求参数
 
 title: Group字段类型的title名称
 fields: Group字段类型的子字段(Array)

 text: Button按钮的名称
 click: Button按钮点击事件名称(通过smart高阶函数注入具体的事件处理方法)

 optionButtonFilter: 操作按钮过滤器<function> (record, optionsButtons) => targetButtonIndex<Array> 接收当前行数据和所 有的talbeShema optionButtons, 返回要显示的目标optionButton数组下标序列。
}
```

## 4、shema特殊功能字段介绍
```
1) columnCount 指定每行显示的列字段数（暂时只支持：1、2、3、4）
例如：columnCount = 4 

2) rowCount 指定默认展开的行数 如果实际行数大于rowCount 则会自动生成"展开/收缩"按钮控制字段的 局部显示和全部显示
例如：rowCount = 1

3) span 字段配置属性 每个字段默认占一列 可通过span配置指定字段所占的列数(1/2/3/4)。
例如：span = 2

4) select字段类型 动态加载option的url配置
例如：{
    key: 'lossCause',
    label: '出险原因',
    placeholder: '请选择出险原因',
    type: FIELD_TYPE.SELECT,
    url: '/api/smart/subClaimSearch/select',
    formatter: (responseData) => { return formatted data .}  --> 针对不同接口的格式差异,必须提供formatter由于格式化接口 
    返回的数据,smart会自动将格式化之后的数据作为select的options选项。
    method: 'post/get' (可选字段),
    param: {requestParam} (可选字段)
  }
```