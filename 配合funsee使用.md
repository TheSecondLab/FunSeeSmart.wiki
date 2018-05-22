## 要求funsee版本高于1.6.0

## 有三点需要配置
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
## SmartServerRouter Config Example:
``` 
module.exports = {
  // 赔案查询
  subClaimSearch: {
    serviceName: 'zaNina',
    path: {
      select: '/za-nina/tac/tacClaimWeb/queryClaimPage',
      update: '',
      insert: '',
      delete: ''
    }
  }
};
```
## Common Server Port Router & Controller
# /server/router/smart.js
``` 
import smartServerRouter from '../../config/smartServerRouter';

const smartRouterGenerator = router => Object.keys(smartServerRouter).map(moduleName => router.post(`/${moduleName}/:mode`, 'smartController.postSmart'));

const smartRouter = router => (smartRouterGenerator(router));

module.exports = smartRouter;
```
# /server/controller/smartController.js
``` 
/**
 * ------------------------------------------------------------------
 * 模块描述说明   funsee-smart Contollers
 * ------------------------------------------------------------------
 */
import smartServerRouter from '../../config/smartServerRouter';
import { postZa } from './commonController';

export const postSmart = async (ctx, next) => {
  const { params: { mode } } = ctx;
  const { request: { path } } = ctx;
  const moduleName = path.split('/')[3];
  const routerConfig = smartServerRouter[moduleName];
  await postZa(routerConfig.path[mode], routerConfig.serviceName)(ctx, next);
};

```