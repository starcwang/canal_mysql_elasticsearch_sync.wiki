## 全量同步接口说明
#### 1.通过表名同步
请求方式：GET    
url：`http://localhost:8828/sync/byTable`     
request：
<table  class="bbcode"> 
<tr>  
<td>参数</td>
<td>是否必须</td>
<td>类型</td>
<td>含义</td>
<td>例子</td>
</tr>
<tr>  
<td>database</td>
<td>是</td>
<td>String</td>
<td>数据库名</td>
<td>info</td>
</tr>
<tr>  
<td>table</td>
<td>是</td>
<td>String</td>
<td>表名</td>
<td>user</td>
</tr>
<tr>  
<td>stepSize</td>
<td>否</td>
<td>Integer</td>
<td>每次读取数据量，默认500</td>
<td>500</td>
</tr>
<tr>  
<td>from</td>
<td>否</td>
<td>Long</td>
<td>开始同步的起始主键，默认是数据库中的最小主键</td>
<td>1</td>
</tr>
<tr>  
<td>to</td>
<td>否</td>
<td>Long</td>
<td>开始同步的结束主键，默认是数据库中的最大主键</td>
<td>100000</td>
</tr>
</table>  

  
example:     
`http://localhost:8828/sync/byTable?database=info&table=user&stepSize=500`