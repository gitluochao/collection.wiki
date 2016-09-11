# 分布式搜索
文档唯一性，由_index,_type,routing-value（通常默认是文档的_id）的组合来确定
## 查询阶段
查询阶段（query phase）,查询向被索引的每个分片副本广播，每个分片在本地执行搜索并且建立了匹配document的优先队列
* 优先队列只存有前n个匹配的document的有序列表。这个优先队列的大小由分页参数from和size决定。要求优先队列能够容纳100个document


    GET /_search
    {
        "from": 90,
        "size": 10
    }
![](http://es.xiaoleilu.com/images/elas_0901.png)
* 1.客户端发送一个search（搜索）请求给Node 3,Node 3创建了一个长度为from+size的空优先级队列。 2.Node 3 转发这个搜索请求到索引中每个分片的原本或副本。每个分片在本地执行这个查询并且结果将结果到一个大小为from+size的有序本地优先队列里去。 3.每个分片返回document的ID和它优先队列里的所有document的排序值给协调节点Node 3。Node 3把这些值合并到自己的优先队列里产生全局排序结果。
* 每一个分片在本地执行查询和建立一个长度为from+size的有序优先队列——这个长度意味着它自己的结果数量就足够满足全局的请求要求。分片返回一个轻量级的结果列表给协调节点。只包含documentID值和排序需要用到的值，例如_score
## 取回阶段
### 深分页
 在本地有序队列进行排序。根据document的数量，分片的数量以及所使用的硬件，对10,000到50,000条结果（1,000到5,000页）深分页是可行的。但是对于足够大的from值，排序过程将会变得非常繁重，会使用巨大量的CPU，内存和带宽。因此，强烈不建议使用深分页。通过设置scan设置搜索类型来禁止排序。
## 搜索选项
  设置一些查询字符串（query-string）可选参数能够影响搜索过程
### 结果震荡
* 想像一下，你正在按照timestamp字段来对你的结果排序，并且有两个document有相同的timestamp。由于搜索请求是在所有有效的分片副本间轮询的，这两个document可能在原始分片里是一种顺序，在副本分片里是另一种顺序。

* 这就是被称为结果震荡（bouncing results）的问题：用户每次刷新页面，结果顺序会发生变化。避免这个问题方法是对于同一个用户总是使用同一个分片。方法就是使用一个随机字符串例如用户的会话ID（session ID）来设置preference参数。
### timeout(超时）

## search_type (搜索类型)
GET /_search?search_type=count

count（计数）

count（计数）搜索类型只有一个query（查询）的阶段。当不需要搜索结果只需要知道满足查询的document的数量时，可以使用这个查询类型。

query_and_fetch（查询并且取回）

query_and_fetch（查询并且取回）搜索类型将查询和取回阶段合并成一个步骤。这是一个内部优化选项，当搜索请求的目标只是一个分片时可以使用，例如指定了routing（路由选择）值时。虽然你可以手动选择使用这个搜索类型，但是这么做基本上不会有什么效果。

dfs_query_then_fetch 和 dfs_query_and_fetch

dfs搜索类型有一个预查询的阶段，它会从全部相关的分片里取回项目频数来计算全局的项目频数。我们将在relevance-is-broken（相关性被破坏）里进一步讨论这个。
## scan &scroll （扫描和滚屏）
* 深度分页代价最高的部分是对结果的全局排序，但如果禁用排序，就能以很低的代价获得全部返回结果。为达成这个目的，可以采用scan（扫描）搜索模式。扫描模式让Elasticsearch不排序，只要分片里还有结果可以返回，就返回一批结果。

* 为了使用scan-and-scroll（扫描和滚屏），需要执行一个搜索请求，将search_type 设置成scan，并且传递一个scroll参数来告诉Elasticsearch滚屏应该持续多长时间。
'GET /old_index/_search?search_type=scan&scroll=1m (1)
{
    "query": { "match_all": {}},
    "size":  1000
}'

https://www.elastic.co/guide/index.html
## 配置分析器
* 第三个重要的索引设置是 analysis 部分，用来配置已存在的分析器或创建自定义分析器来定制化你的索引。
* 我们创建了一个新的分析器，叫做 es_std，并使用预定义的西班牙语停用词：
'PUT /spanish_docs
{
    "settings": {
        "analysis": {
            "analyzer": {
                "es_std": {
                    "type":      "standard",
                    "stopwords": "_spanish_"
                }
            }
        }
    }
}'

## 自定义分析器

### 字符过滤器

### 分词器

### 标记过滤器

    {
        "settings": {
            "analysis": {
                "char_filter": {
                    "&_to_and": {
                        "type":       "mapping",
                        "mappings": [ "&=> and "]
                }},
                "filter": {
                    "my_stopwords": {
                        "type":       "stop",
                        "stopwords": [ "the", "a" ]
                }},
                "analyzer": {
                    "my_analyzer": {
                        "type":         "custom",
                        "char_filter":  [ "html_strip", "&_to_and" ],
                        "tokenizer":    "standard",
                        "filter":       [ "lowercase", "my_stopwords" ]
                }}
    }}}

* 除非我们告诉 Elasticsearch 在哪里使用，否则分析器不会起作用。我们可以通过下面的映射将它应用在一个 string 类型的字段上：

    PUT /my_index/_mapping/my_type
    {
        "properties": {
            "title": {
                "type":      "string",
                "analyzer":  "my_analyzer"
            }
        }
    }

## 元数据

### 根对象
映射的最高一层被称为 根对象，它可能包含下面几项：

    一个 properties 节点，列出了文档中可能包含的每个字段的映射

    多个元数据字段，每一个都以下划线开头，例如 _type, _id 和 _source

    设置项，控制如何动态处理新的字段，例如 analyzer, dynamic_date_formats 和 dynamic_templates。

    其他设置，可以同时应用在根对象和其他 object 类型的字段上，例如 enabled, dynamic 和 include_in_all

属性

我们已经在【核心字段】和【复合核心字段】章节中介绍过文档字段和属性的三个最重要的设置：

type： 字段的数据类型，例如 string 和 date

index： 字段是否应当被当成全文来搜索（analyzed），或被当成一个准确的值（not_analyzed），还是完全不可被搜索（no）

analyzer： 确定在索引和或搜索时全文字段使用的 分析器。

我们将在下面的章节中介绍其他字段，例如 ip, geo_point 和 geo_shape

### 元数据：——source字段
 默认情况下，elasticsearch用JSON字符串来表示文档主体保存在_source字段中，像其他字段一样，在写入硬盘前压缩
 禁用source字段
    PUT /my_index
    {
        "mappings": {
            "my_type": {
                "_source": {
                    "enabled":  false
                }
            }
        }
    }

### 元数据 _all字段
* 我们介绍了 _all 字段：一个所有其他字段值的特殊字符串字段。query_string 在没有指定字段时默认用 _all 字段查询。

### 文档ID
_id：文档的字符串 ID

_type：文档的类型名

_index：文档所在的索引

_uid：_type 和 _id 连接成的 type#id

* 默认情况下，_uid 是被保存（可取回）和索引（可搜索）的。_type 字段被索引但是没有保存，_id 和 _index 字段则既没有索引也没有储存，它们并不是真实存在的。

* _id 字段有一个你可能用得到的设置：path 设置告诉 Elasticsearch 它需要从文档本身的哪个字段中生成 _id
    PUT /my_index
    {
        "mappings": {
            "my_type": {
                "_id": {
                    "path": "doc_id" <1>
                },
                "properties": {
                    "doc_id": {
                        "type":   "string",
                        "index":  "not_analyzed"
                    }
                }
            }
        }
    }

对bulk有影响有性能影响，处理请求的节点将不能仅仅靠解析元数据来决定分配给那个分片，而需要解析整个文档主体

## 动态映射
* 当 Elasticsearch 遭遇一个位置的字段时，它通过【动态映射】来确定字段的数据类型且自动将该字段加到类型映射中。

* 有时这是理想的行为，有时却不是。或许你不知道今后会有哪些字段加到文档中，但是你希望它们能自动被索引。或许你仅仅想忽略它们。特别是当你使用 Elasticsearch 作为主数据源时，你希望未知字段能抛出一个异常来警示你。可以如下通过dynamic字段来索引
    PUT /my_index
    {
        "mappings": {
            "my_type": {
                "dynamic":      "strict", <1>
                "properties": {
                    "title":  { "type": "string"},
                    "stash":  {
                        "type":     "object",
                        "dynamic":  true <2>
                    }
                }
            }
        }
    }
## 索引别名
前面提到的重新索引过程中的问题是必须更新你的应用，来使用另一个索引名。索引别名正是用来解决这个问题的！

索引 别名 就像一个快捷方式或软连接，可以指向一个或多个索引，也可以给任何需要索引名的 API 使用。别名带给我们极大的灵活性，允许我们做到：

    在一个运行的集群上无缝的从一个索引切换到另一个
    给多个索引分类（例如，last_three_months）
    给索引的一个子集创建 视图

我们以后会讨论更多别名的使用场景。现在我们将介绍用它们怎么在零停机时间内从旧的索引切换到新的索引。

这里有两种管理别名的途径：_alias 用于单个操作，_aliases 用于原子化多个操作。

在这一章中，我们假设你的应用采用一个叫 my_index 的索引。而事实上，my_index 是一个指向当前真实索引的别名。真实的索引名将包含一个版本号：my_index_v1, my_index_v2 等等。

开始，我们创建一个索引 my_index_v1，然后将别名 my_index 指向它：

PUT /my_index_v1 <1>
PUT /my_index_v1/_alias/my_index <2>

<1> 创建索引 my_index_v1。

<2> 将别名 my_index 指向 my_index_v1。

你可以检测这个别名指向哪个索引：