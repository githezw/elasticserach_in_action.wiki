# 搜索数据
{  
"query":{  
&emsp;"match_all":{}  
 },  
"_source":["xxx","xx"]&emsp;--返回的字段名  
"from":10,&emsp;--分页起始    
"size":10&emsp;--分页每页的size    
}  

## 基础查询  
**match_all**&emsp;返回所有文档  
1.希望使用过滤器(完全不关心文档得分)而不是查询的时候  
2.希望返回被搜索的全部文档  
  
**query_string**&emsp;默认情况下会搜索_all字段(太强大，有风险)  
{"query":{"query_string":{"query":"xxx"}}}
  
**term查询和term过滤器**&emsp;可以指定需要搜索的文档字段。字段没有经过分析,文档中的词条必须要精确匹配。  
{"query":{"term":{"tags":"xxx"}}}  
  
**terms查询**&emsp;可以搜索文档字段中的多个词条  
{"query":{"term":{"tags":["XXX1","XXX2"]}}}  
minimum_should_match 可以强制规定每篇文档中匹配词条的最小数量  
  
**match查询**  
1.布尔查询行为&emsp;默认or操作符  
{"query":{"match":{"name":"xxx xxx", "operator": "and"}}}  
2.词组查询行为&emsp;slop=1,代表词条中间有1个间隔，默认0  
{"query":{"match":{"name":{"type":"phrase","query":"xxx1 xxx2","slop":1}}}}    
3.phrase_prefix查询&emsp;和词组中最后一个词条进行前缀匹配, eg.匹配字段需要包含xxx1和另一个以xxx2开头的词条。max_expansions设置最大的前缀扩展数量  
{"query":{"match":{"name":{"type":"phrase_prefix","query":"xxx1 xxx2","max_expansions":1}}}}  
4.multi_match匹配多个字段&emsp;允许搜索多个字段的值  
{"query":{"multi_match":{"query":"xxx xxx", "fields": ["xxx1","xxx2"]}}}  

## 组合查询和复合查询  
must-只有匹配上查询的结果才会返回    
should-只有匹配上指定数量子句的文档才会被返回&emsp;minimum_should_match 最小的should子句匹配数,没有must默认1，有must默认0  
must_not-匹配查询的文档会被移出结果集合  
{"query":{"bool":{"must":[{"term":{"attendees":"xxx"}}],"should":[{"term":{"attendees":"xxx1"}},{"term":{"attendees":"xxx2"}}],"must_not":[{"range":{"date":{"lt":"xxxx-xx-xx"}}}],"minimum_should_match":1}}}   
也可用bool过滤器版本-省略  

## 过滤器
比普通查询更快，还可以被缓存。过滤器不需要给文档计算得分，而查询需要给文档计算得分才返回文档;  
过滤结果在位集合中缓存;  
{  
"query":{  
&emsp;"filtered":{  
&emsp;&emsp;"query":{"match":{"title":"xxx"}},  
&emsp;&emsp;"filter":{"term":{"host": "xxx"}}  
&emsp;}  
}} 
  
## 进阶match和过滤器查询  
**range查询和过滤器**  
适用于数字、日期、字符串&emsp;  
查询：{"query":{"range":{"create_on":{"gt":"xxxx-xx-xx","lt":"xxxx-xx-xx"}}}}  
过滤器：{"query":{"filtered":{"query":{"match_all":{}},"filter":{"range":{"create_on":{"gt":"xxxx-xx-xx","lt":"xxxx-xx-xx"}}}}}}  
**prefix查询和过滤器**  
根据前缀来搜索词条，但搜索前缀不会被分析  
查询：{"query":{"prefix":{"title":"xxx"}}}   
过滤器：{"query":{"filtered":{"query":{"match_all":{}},"filter":{"prefix":{"title":"xxx"}}}}}  
  
## 使用过滤器查询字段存在性  
默认情况下，下边两个都会被缓存  
**exists过滤器**  
只查找在特定字段有值的文档  
{"query":{"filtered":{"query":{"match_all":{}},"filter":{"exists":{"field":"location.geolocation"}}}}}    
**missing过滤器**  
可以搜索字段里没有值或是映射时指定的默认值文档&emsp;existence=true，字段不存在，existence=false，字段存在但值为null_value  
{"query":{"filtered":{"query":{"match_all":{}},"filter":{"missing":{"field":"xxx","existence":true,"null_value":true}}}}}   

## 聚集  
### 度量聚集：  
min, max, sum, avg, value_count...  
高级统计：平方，方差，标准差  
近似统计：百分位（设置百分比区间）&emsp;基数cardinality（某字段唯一值数量，近似计算）  
### 多桶型聚集：  
**词条聚集term aggregation**：返回文档中每个词条的频率  
--include 匹配词条，exclude 不匹配词条，优先级更高，eg. "include": ".*search.*", min_doc_count：最小文档数
--显著词条 significant_terms 哪些词条比通常情况有更高的频率  
--background_filter不用使用索引的全部文档  
**范围聚集range aggregation**：根据范围创建不同的桶  
--to,from 包含最小值，不包含最大值  
--date_range 放在范围中的是日期字符串，format定义日期格式  
**直方图聚集histogram aggregation**：定义间距值来构建多个桶  
--date_histogram 用于日期  
--interval 定义间隔
嵌套聚集nested aggregation，反嵌套聚集reverse nested aggregation，子聚集children aggregation，返回前N个结果的top_hits  
地理距离聚集   
**单桶聚集**  
--global&emsp;包含索引所有的文档  
--filter和filters&emsp;包含若干和过滤器相匹配的文档,限制聚集所统计的文档，不会影响查询结果  
--missing&emsp;包含那些缺乏某个特定字段的文档  

## 文档间的关系 
### 对象关系--将一个对象作为文档字段的值  
&emsp;--适用于每次查询一个字段，查询多个字段会有问题(对象没有边界)；更新一个单独对象，需要重新索引整篇文档  
### 嵌套文档--必须将type设置成nested，和对象类型做区分   
&emsp;--嵌套查询和过滤器可以在文档的边界内搜索  
&emsp;--跨对象的匹配  
&emsp;&emsp;include_in_root:嵌套文档的字段也会被索引到根文档  
&emsp;&emsp;include_in_parent:可以将某个嵌套文档的字段索引到最近的父辈文档中  
&emsp;&emsp;nested查询或过滤器，需要指定path参数  
&emsp;&emsp;score_mode 为整个分组文档给出一个得分  
&emsp;&emsp;inner_hits展示匹配上的嵌套文档  
&emsp;&emsp;按照内嵌文档数值排序,mode:min,max,sum,avg  
&emsp;&emsp;相比于对象关系查询要更慢；更新子辈需重新索引整篇文档
### 父子关系  
### 反规范化  


 

# 更新文档
> 1. 检索现有文档
> 2. 进行修改
> 3. 删除旧的文档，在原位置索引新的文档

若之前文档不存在，更新操作会失败，这种情况下可以使用upsert。  
并发控制使用文档的版本号，乐观锁模式。  
索引的时候直接加上版本号可直接修改文档，若版本号冲突，则更新失败。  

# 删除数据
> * 删除单个文档
> * 删除多篇文档
> * 删除所有文档
> * 删除索引（无法读取和写入）

