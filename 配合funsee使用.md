## 要求funsee版本高于1.6.0

## 有三点需要配置
```
1、smartReducer 需要手动在项目的/shared/common/reducer中手动bindReducer。
2、smartSaga 需要手动在/shared/common/saga中手动fork。
3、smart服务端路由配置。在/config/下添加funseeSmartConfig.js。
约定规则
module.exports = {
  responseFormatter: (response) => { //return formated response}, //if needed
  serverRouter: {
    moduleName: {
      serviceName: '',
      path: {
        select: '',
        update: '',
        insert: '',
        delete: ''
      }
    }
  }
};

```
## funseeSmartConfig.js Example:
``` 
module.exports = {
  responseFormatter: (response) => {
    const { totalCount, pageSize, pageNum } = response;
    response.extraInfo = {
      totalCount,
      pageNum,
      pageSize
    };
    delete response.totalCount;
    delete response.pageNum;
    delete response.pageSize;

    return response;
  },
  serverRouter: {
    orgnizationUser: {
      serviceName: 'default',
      path: {
        select: '/organizationUser/findPage',
        update: '/organizationUser/updateByPrimaryKey',
        insert: '/organizationUser/create'
      }
    }
  }
};
```
## Add funseeSmartMidWare to funsee project
# funsee.dev[/test/pre/prd].js
``` 
import { funseeSmartMidWare } from 'funsee-smart';
import funseeSmartConfig from './funseeSmartConfig';
module.exports = {
    // middleWares
    customMiddleware: [{
      name: funseeSmartMidWare,
      param: funseeSmartConfig,
      sort: '5000',
      desc: 'funsee-smart middleware'
    }]
};
```
