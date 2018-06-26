# smart支持的所有字段类型都在FIELD_TYPE中定义
## import { FIELD_TYPE } from 'funsee-smart';
## FIELD_TYPE字段类型介绍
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
## schema字段常用属性介绍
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
 
 title: Group字段类型的title名称

 text: Button按钮的名称
 click: Button按钮点击事件名称(通过smart高阶函数注入具体的事件处理方法)
}
```

## shema特殊功能字段介绍
```
1、columnCount 指定每行显示的列字段数（暂时只支持：1、2、3、4）
例如：columnCount = 4 

2、rowCount 指定默认展开的行数 如果实际行数大于rowCount 则会自动生成"展开/收缩"按钮控制字段的 局部显示和全部显示
例如：rowCount = 1

3、span 字段配置属性 每个字段默认占一列 可通过span配置指定字段所占的列数(1/2/3/4)。
例如：span = 2

4、select字段类型 动态加载option的url配置
例如：{
    key: 'lossCause',
    label: '出险原因',
    placeholder: '请选择出险原因',
    type: FIELD_TYPE.SELECT,
    url: '/api/smart/subClaimSearch/select'
  }
同时,需要增加对应的schemaHandler请求处理逻辑
例如：
import { smart, CRUD, FIELD_TYPE } from 'funsee-smart';
import { loadData } from '../../../common/service';
import * as schema from './schema';
export default smart({
  moduleName: 'subClaimSearch',
  schema,
  schemaHandler: (schema, props) => {
    const { querySchema: { fields } } = schema;
    if (Array.isArray(fields)) {
      fields.forEach((item, index, _self) => {
        if (item.type === FIELD_TYPE.SELECT && item.url && !item.done) {
          loadData(item.url, {
            pageNum: 1, pageSize: 10, param: {}, extraInfo: {}
          }).then((data) => {
            _self[index].options = data.map(item => ({ key: item.accidentDate, value: item.campaignDefName }));
          });
          item.done = true;
        }
      });
    }
  }
})(CRUD);
```