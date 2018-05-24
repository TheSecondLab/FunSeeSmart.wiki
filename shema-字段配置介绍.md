# smart支持的所有字段类型都在FIELD_TYPE中定义
## import { FIELD_TYPE } from 'funsee-smart';
```
1、smartReducer 需要手动在项目的/shared/common/reducer中手动bindReducer。
2、smartSaga 需要手动在/shared/common/saga中手动fork。
3、smart服务端路由配置。在/config/下添加smartServerRouter.js并在server端增加通用的smart路由读取处理逻辑。
smartServerRouter 约定规则
 * {
 *    moduleName: {
 *      serviceName: service anme,
 *      operationMode:  service path
 *    }
 * }

```