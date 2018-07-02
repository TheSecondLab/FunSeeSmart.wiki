# funsee-smart代码结构介绍
```
├── common
│   ├── constant.js   --> const file for shema field type management
│   └── service.js  --> request services for redux-saga (use funsee-request)
├── components  --> all componetns directory
│   ├── crud  
│   ├── editForm
│   ├── index.js
│   ├── pagination
│   ├── panel
│   ├── searchForm
│   └── table
├── redux --> redux related files
│   ├── action.js 
│   ├── reducer.js
│   └── saga.js
└── util
    ├── decorators.js  --> common decorator for quick call (main two decorators: autobind & smart)  
    ├── generator.js -->  fieldBuilder & formBuilder & tableBuilder 
    ├── notification.js 
    ├── selectors.js  --> selectors for redux connect & saga select
    └── stragies.js  --> stragies for fieldBuilder generator
```
