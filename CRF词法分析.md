# CRF中文分词、词性标注与命名实体识别

这是另一套[基于CRF的词法分析系统](https://github.com/hankcs/HanLP/blob/master/src/test/java/com/hankcs/demo/DemoCRFLexicalAnalyzer.java)，类似[感知机词法分析器](https://github.com/hankcs/HanLP/wiki/%E7%BB%93%E6%9E%84%E5%8C%96%E6%84%9F%E7%9F%A5%E6%9C%BA%E6%A0%87%E6%B3%A8%E6%A1%86%E6%9E%B6)，提供了完善的训练与分析接口。
![uml](http://wx1.sinaimg.cn/large/006Fmjmcly1fpvuqbfzq1j315o0iimzh.jpg)

CRF的效果比感知机稍好一些，然而训练速度较慢，目前也不支持在线学习。

默认模型训练自[OpenCorpus/pku98/199801.txt](https://github.com/hankcs/OpenCorpus/tree/master/pku98)，随`1.6.2`以上版本发布。

语料格式等与[感知机词法分析器](https://github.com/hankcs/HanLP/wiki/%E7%BB%93%E6%9E%84%E5%8C%96%E6%84%9F%E7%9F%A5%E6%9C%BA%E6%A0%87%E6%B3%A8%E6%A1%86%E6%9E%B6)相同，请先阅读《[感知机词法分析器](https://github.com/hankcs/HanLP/wiki/%E7%BB%93%E6%9E%84%E5%8C%96%E6%84%9F%E7%9F%A5%E6%9C%BA%E6%A0%87%E6%B3%A8%E6%A1%86%E6%9E%B6)》。

## 中文分词

### 训练

```java
        CRFSegmenter segmenter = new CRFSegmenter(null);
        segmenter.train("data/test/pku98/199801.txt", CWS_MODEL_PATH);
```

输出为HanLP私有的二进制模型，有兴趣的话还可以通过命令导出为兼容CRF++的纯文本格式。

```
java -cp hanlp.jar com.hankcs.hanlp.model.crf.crfpp.crf_learn -T cws.bin cws.txt
```

#### 与CRF++兼容

由于C++的运行效率和内存效率优于Java，所以推荐直接利用CRF++执行大规模训练。

首先将人民日报语料转换为CRF++格式：

```java
        CRFSegmenter segmenter = new CRFSegmenter(null);
        segmenter.convertCorpus("data/test/pku98/199801.txt", "data/test/crf/cws-corpus.tsv");
```

然后准备一份特征模板，或者直接用HanLP默认的：

```java
        segmenter.dumpTemplate("data/test/crf/cws-template.txt");
```

接着用CRF++的`crf_learn`执行训练：

```
crf_learn cws-template.txt cws-corpus.tsv cws -t
```

- 此处必须使用`-t`命令CRF++输出文本格式的模型`cws.txt`
- HanLP只兼容CRF++的文本模型，不兼容二进制

最后利用HanLP中的`crf_learn`将`cws.txt`转换为HanLP的私有二进制格式：

```
java -cp hanlp.jar com.hankcs.hanlp.model.crf.crfpp.crf_learn -C cws.txt cws.bin 
```

### 预测

可通过如下方式加载：

```java
        CRFSegmenter segmenter = new CRFSegmenter(CWS_MODEL_PATH);
        List<String> wordList = segmenter.segment("商品和服务");
        System.out.println(wordList);
```

不传入模型路径时将默认加载配置文件指定的模型。

## 词性标注

CRF词性标注器的训练与加载与中文分词类似，对应`CRFPOSTagger`。

## 命名实体识别

CRF命名实体识别也是类似的用法，对应`CRFNERecognizer`。

## CRF词法分析器

训练了`1`至`3`个模型后，可以构造CRF词法分析器：

```java
    /**
     * 构造CRF词法分析器
     *
     * @param cwsModelPath CRF分词器模型路径
     * @param posModelPath CRF词性标注器模型路径
     * @param nerModelPath CRF命名实体识别器模型路径
     */
    public CRFLexicalAnalyzer(String cwsModelPath, String posModelPath, String nerModelPath) throws IOException
    
    /**
     * 加载配置文件指定的模型
     *
     * @throws IOException
     */
    public CRFLexicalAnalyzer() throws IOException
```

构造后可以调用`analyze`接口或与旧接口兼容的`seg`:

```java
        CRFLexicalAnalyzer analyzer = new CRFLexicalAnalyzer();
        String[] tests = new String[]{
            "商品和服务",
            "上海华安工业（集团）公司董事长谭旭光和秘书胡花蕊来到美国纽约现代艺术博物馆参观",
            "微软公司於1975年由比爾·蓋茲和保羅·艾倫創立，18年啟動以智慧雲端、前端為導向的大改組。" // 支持繁体中文
        };
        for (String sentence : tests)
        {
            System.out.println(analyzer.analyze(sentence));
            System.out.println(analyzer.seg(sentence));
        }
```

在`1.6.2`以上版本中，所有的词法分析接口都同时支持简繁。

## 参考文献

1. [CRF++模型格式说明](http://www.hankcs.com/nlp/the-crf-model-format-description.html)
2. [CRF分词的纯Java实现](http://www.hankcs.com/nlp/segment/crf-segmentation-of-the-pure-java-implementation.html)
3. [CRF++代码分析](http://www.hankcs.com/ml/crf-code-analysis.html)
4. 鸣谢：在zhifac的[crf4j](https://github.com/zhifac/crf4j) 基础上做了一些优化与改进
5. [条件随机场](http://www.hankcs.com/ml/conditional-random-field.html)

