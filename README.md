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

```mermaid
flowchart TD
    A["new.csv + images/<br/>筛选后的训练数据与图片"] --> B["multimodal_pipeline.py / build_dataset<br/>清洗字段、生成中文描述、提取关键词、补充训练字段"]
    B --> C["dataset_multimodal.csv<br/>多模态训练数据集"]
    C --> D["multimodal_pipeline.py / train_model<br/>划分数据集并训练图文联合分类模型"]
    D --> E["checkpoints/<br/>multimodal.pt + label_map.json"]
    D --> F["result/<br/>训练曲线与评估结果"]
    D --> G["build_retrieval_index<br/>基于训练后特征建立商品检索库"]
    G --> H["retrieval/<br/>retrieval_index.npz + retrieval_meta.csv"]
```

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
    I --> J["提取图片和文本的联合特征"]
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
