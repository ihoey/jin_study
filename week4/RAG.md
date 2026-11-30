
离线索引阶段、/在线索引阶段

离线索引阶段（提前跑，文档变了才重跑）：文档解析 切片（node） 文本向量化  存入向量入库
在线阶段（用户提问时实时跑）：用户问题-》query向量化 -》 相似度检索 -》拼prompt -》 输出回答

总结： RAG是开卷考试   卷子（检索到的资料）不对，模型在强也打不对

#### 2个基础概念
- Document: 一整篇原始文档
- Node:文档切出来的碎片，是后续检索的最小单元，每个Node上都会带上metadata(文件路径，来源)
？？问题来了？是按照什么规则切的文档呢？
元数据： 证据来源
关键词检索和排序：检索找出候选证据，排序决定优先看那一条


1 llama-index :RAG 框架本地，封装文档加载器，分块器，索引，query engine这些组件，不用自己手写文档解析和文档切分逻辑  
2 python-dotenv 读取环境变量，用来把api key 写在env文件里，不要硬编码在代码里
```
uv pip install llama-index python-dotenv
```

location 帮你验证答案有没有原文依据，source告诉你查哪份文件，location告诉你查文件的那一块

第一步：找对文件
```
from pathlib import Path
from llama_index.core import Document

folder = Path(__file__).resolve().parent
prd_path = folder / "科技创新规划与需求管理平台_科技情报管理_PRD.docx"
print(prd_path.name)
print("文件存在：", prd_path.is_file())
```
#### 从 Word 里读出正文
.docx本质上是一个ZIP压缩包，Word 是正文保存在包内的word/document.xml
```
from zipfile import ZipFile
from xml.etree import ElementTree

with ZipFile(prd_path) as word_file:
    xml_data = word_file.read("word/document.xml")

print("XML 字节数：", len(xml_data))
```
#### 创建document，Document 装着整份 PRD 的正文
```
document = Document(
    text="\n\n".join(paragraphs),
    metadata={"file_name": prd_path.name},
)
```
#### 把document切成Node
用llamaindex把之前创建的document切成多个节点，
这次有两个参数：
- chunk_size=300 控制每块的长度预算。我们用 tokenizer=list，把字符串拆成一个个字符来计数，方便本地练习。
- chunk_overlap=0 表示先关闭重叠。以后如果发现某条规则和它的适用条件被切到两块，再观察增加重叠有什么效果。
这里传 [document]，因为 get_nodes_from_documents() 接收的是一组文档。即使只有一份 PRD，也用列表包起来
```
from llama_index.core.node_parser import SentenceSplitter

拆分的chunk_size
splitter = SentenceSplitter(
    chunk_size=600,
    chunk_overlap=0,
    tokenizer=list,
)
nodes = splitter.get_nodes_from_documents([document])

print("节点数量：", len(nodes))
print("第一个节点的来源：", nodes[0].metadata["file_name"])
print("第一个节点的正文：")
print(nodes[0].text)
```
多个文件的话，就使用循环
`glob("*.docx")` 只找 docs 这一层。如果文档分在多个子文件夹里，把它换成 rglob("*.docx")
```
documents = []
for path in sorted(docs_dir.glob("*.docx")):
    if path.name.startswith("~$"):
        continue  # 跳过 Word 打开文件时生成的临时文件

    paragraphs = read_paragraphs(path)
    if not paragraphs:
        print("没读到正文，跳过：", path.name)
        continue

    documents.append(
        Document(
            text="\n\n".join(paragraphs),
            metadata={"file_name": path.name},
        )
    )
nodes = splitter.get_nodes_from_documents(documents)
```