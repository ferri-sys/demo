## 1. 项目整体链路

```mermaid
flowchart TD
    A["data.csv + images/<br/>原始商品数据与图片"]
    A --> D["filter_chinese_rows.py<br/>筛出含中文样本"]
    D --> E["class.txt<br/>限定类别并映射到大类"]
    E --> F["new.csv<br/>筛选后的训练数据"]
    F --> G["copy_images_from_new_csv.py<br/>复制筛选图片"]
    F --> H["multimodal_pipeline.py / build_dataset<br/>补充训练字段"]
    H --> I["dataset_multimodal.csv<br/>多模态训练数据集"]
    I --> J["multimodal_pipeline.py / train_model<br/>训练分类模型"]
    J --> K["checkpoints/multimodal.pt<br/>模型权重文件"]
    J --> L["checkpoints/label_map.json<br/>类别映射文件"]
    J --> M["result/<br/>训练结果与评估图"]
    J --> N["build_retrieval_index<br/>建立商品检索库"]
    N --> O["retrieval/retrieval_index.npz<br/>向量索引文件"]
    N --> P["retrieval/retrieval_meta.csv<br/>索引描述信息文件"]
   
    K --> Q["app_streamlit.py<br/>批量上传图片并展示结果"]
    L --> Q
    O --> Q
    P --> Q
```

## 2. 数据集构建与模型训练

```mermaid
flowchart TD
    A["new.csv + images/<br/>筛选后的训练数据与图片"] --> B["multimodal_pipeline.py / build_dataset<br/>构建训练数据集"]
    B --> C["数据集处理<br/>清洗标题、描述、类别<br/>生成 image_path、description_zh、keywords、gen_description"]
    C --> D["dataset_multimodal.csv<br/>多模态训练数据集"]

    D --> E["multimodal_pipeline.py / train_model<br/>开始训练"]
    E --> F["训练框架<br/>PyTorch + torchvision + transformers"]
    E --> G["数据划分<br/>按类别分层切分 train / val / test = 8 : 1 : 1"]
    E --> H["数据加载<br/>Dataset + DataLoader<br/>图片 Resize 224x224 + Normalize<br/>文本使用 bert-tiny tokenizer，max_length=128"]
    E --> I["模型结构<br/>图像编码器 MobileNetV3-small<br/>文本编码器 prajjwal1/bert-tiny<br/>图像/文本分别映射到 256 维后拼接<br/>最后接线性分类层"]
    E --> J["训练方式<br/>优化器 AdamW，lr=2e-4<br/>分类损失 CrossEntropyLoss<br/>对齐损失为图文双向匹配损失<br/>总损失 = 分类损失 + align_weight * 对齐损失"]
    F --> K["训练循环<br/>按 epoch 迭代，计算训练损失与验证集准确率"]
    G --> K
    H --> K
    I --> K
    J --> K

    K --> L["训练输出"]
    L --> M["checkpoints/multimodal.pt<br/>保存模型权重"]
    L --> N["checkpoints/label_map.json<br/>保存类别映射"]
    L --> O["result/<br/>保存损失曲线、验证准确率、测试准确率、混淆矩阵等结果"]

    K --> P["build_retrieval_index<br/>基于训练后的融合特征建立检索库"]
    P --> Q["索引构建过程<br/>过滤低质量描述<br/>用 model.encode 提取图文融合向量<br/>做 L2 归一化后写入索引"]
    Q --> R["retrieval/retrieval_index.npz<br/>保存商品向量索引"]
    Q --> S["retrieval/retrieval_meta.csv<br/>保存图片路径、类别、描述信息"]
```

## 3. 模型结构

```mermaid
flowchart TD
    A["图片输入<br/>224x224 RGB"] --> B["MobileNetV3-small<br/>图像编码器"]
    B --> C["image_proj<br/>线性层映射到 256 维"]

    D["文本输入<br/>description_zh"] --> E["bert-tiny tokenizer<br/>截断/补齐到 128"]
    E --> F["prajjwal1/bert-tiny<br/>文本编码器"]
    F --> G["取 CLS 向量"]
    G --> H["text_proj<br/>线性层映射到 256 维"]

    C --> I["特征拼接<br/>图像 256 维 + 文本 256 维"]
    H --> I
    I --> J["classifier<br/>线性分类层"]
    J --> K["类别 logits"]
    K --> L["预测商品类别"]

    C --> M["图像特征归一化"]
    H --> N["文本特征归一化"]
    M --> O["图文相似度矩阵"]
    N --> O
    O --> P["图文对齐损失"]

    K --> Q["分类损失"]
    P --> R["总损失 = 分类损失 + align_weight * 对齐损失"]
    Q --> R
```

## 4. 前端推理链路

```mermaid
flowchart TD
    A["app_streamlit.py<br/>打开前端页面"] --> B["上传一张或多张商品图片"]
    B --> C["load_artifacts<br/>加载模型与类别映射"]
    C --> D["checkpoints/multimodal.pt<br/>读取模型权重"]
    C --> E["checkpoints/label_map.json<br/>读取类别编号对应关系"]
    C --> F["加载文本处理和图片预处理规则"]
    B --> G["load_index<br/>加载商品检索库"]
    G --> H["retrieval_index.npz + retrieval_meta.csv<br/>读取向量索引和历史描述"]
    D --> I["run_prediction_images<br/>逐张图片执行预测"]
    E --> I
    F --> I
    H --> I
    I --> J["提取图片特征"]
    J --> K["预测商品所属大类"]
    J --> L["生成查询向量"]
    L --> M["在检索库中查找最相似商品"]
    M --> N{"是否找到合适描述"}
    N -->|是| O["使用检索到的商品描述"]
    N -->|否| P["使用模板生成描述"]
    O --> Q["汇总类别、关键词、描述"]
    P --> Q
    Q --> R["页面展示结果表格和图片预览"]
    R --> S["导出预测结果文件"]
```
