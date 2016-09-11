http://obtao.com/blog/2014/04/elasticsearch-advanced-search-and-nested-objects/
# 倒排索引 + 相似度算法 
## 分析和分析器
* 把一段文本块处理成使用倒排索引的词（term）
* 标准化这些词为标准形式，提高他们的“可搜索性” ，“查全率”

## 字符过滤器
* 首先字符串经过字符过滤器(character filter)，它们的工作是在标记化前处理字符串。字符过滤器能够去除HTML标记，或者转换"&"为"and"。

## 分词器
* 空格，逗号分隔适用于英文，但是不适合中文

## 标记过滤
* 最后，每个词都通过所有标记过滤(token filters)，它可以修改词（例如将"Quick"转为小写），去掉词（例如停用词像"a"、"and"、"the"等等），或者增加词（例如同义词像"jump"和"leap"）
* elasticsearch 提供了很多开箱即用的字符过滤器，分词器和标记过滤器。 自定义分析器
### 分析器种类
Set the shape to semi-transparent by calling set_trans(5)

* 1.标准分析器、
  * Elasticsearch默认使用的分析器。对于文本分析，它对于任何语言都是最佳选择（译者注：就是没啥特殊需求，对于任何一个国家的语言，这个分析器就够用了）。它根据Unicode Consortium的定义的单词边界(word boundaries)来切分文本，然后去掉大部分标点符号。最后，把所有词转为小写。产生的结果为：

  * set, the, shape, to, semi, transparent, by, calling, set_trans, 5

* 2.简单分析器
  * 简单分析器将非单个字母的文本切分，然后把每个词转为小写。产生的结果为：
  * set, the, shape, to, semi, transparent, by, calling, set, trans

* 3.空格分析器
  * 空格分析器依据空格切分文本。它不转换小写。产生结果为：
  * et, the, shape, to, semi-transparent, by, calling, set_trans(5)

* 4.语言分析器
  * 特定语言分析器适用于很多语言。它们能够考虑到特定语言的特性。例如，english分析器自带一套英语停用词库——像and或the这些与语义无关的通用词。这些词被移除后，因为语法规则的存在，英语单词的主体含义依旧能被理解（译者注：stem English words这句不知道该如何翻译，查了字典，我理解的大概意思应该是将英语语句比作一株植物，去掉无用的枝叶，主干依旧存在，停用词好比枝叶，存在与否并不影响对这句话的理解。）。
  * set, shape, semi, transpar, call, set_tran, 5
## 当分析器被使用
  * 当查询全文字段时，查询将使用相同的分析器来分析查询字符串。产生正确的词列表
  * 当你查询一个确切值（exact value）字段，查询将不分析查询字符串，但是你自己可以指定。

### 查看mapping
* http://192.168.193.106:9200/jmi_ware/_mapping/search

### 查看分词
* http://192.168.193.106:9200/_analyze?analyzer=standard&text=Text%20to%20analyze
### es mapping 
* 你可以向已有映射中增加字段，但你不能修改它。如果一个字段在映射中已经存在，这可能意味着那个字段的数据已经被索引。如果你改变了字段映射，那已经被索引的数据将错误并且不能被正确的搜索到。
## 结构化查询
### 请求体查询
### 最重要的查询过滤语句
* term过滤：精确匹配某些值，比如数字，日期，布尔值，not_analyzed的字符串

* terms过滤：terms跟term有点类似，但是terms运行指定多个匹配条件。

* range过滤
* exists 和 missing 过滤
* bool 过滤
bool 查询与 bool 过滤相似，用于合并多个查询子句。不同的是，bool 过滤可以直接给出是否匹配成功， 而bool 查询要计算每一个查询子句的 _score （相关性分值）。

must:: 查询指定文档一定要被包含。

must_not:: 查询指定文档一定不要被包含。

should:: 查询指定文档，有则可以为文档相关性加分。

## TF/IDF 相识度分析（检索词频率/反向文档频率）
* 检索词频率 检索词 在字段中出现的次数
* 反向文档频率： 检索词 在当前文档中出现的次数与索引中其他文档的出现总数比率
## 数据字段 (elasticsearc 会将所有字段加载到内存中)
*　对一个字段进行排序
*　对一个字段进行聚合
* 某些过滤，比如地理位置过滤
* 某些与字段相关的脚本计算




