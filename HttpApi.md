## 全量同步接口说明
#### 1.通过表名同步
url：`http://localhost:8828/sync/byTable      

request：     
| 参数 | 是否必须 | 类型 | 含义 | 例子 |
| ------------- | ------------- | ----- |
| database | 是 | String | 数据库名 | info |
| table | 是 | String | 表名 | user |
| stepSize | 否 | Integer | 每次读取数据量，默认500 | 500 |