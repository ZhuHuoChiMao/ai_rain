# AI Rain

AI Rain 是一个基于天气历史数据的降水量回归预测实验项目。项目当前以 Jupyter Notebook 的形式组织，主要流程包括 Parquet 天气数据预处理、特征构建、Qwen3 回归模型训练，以及模型推理测试。

## 项目文件

- `aiappfull.ipynb`：完整实验 notebook，包含数据预处理、模型训练、依赖安装、结果检查和测试推理代码。

## 功能概览

1. 使用 Dask 读取 `/content/train-*.parquet` 天气数据。
2. 清洗关键字段，删除缺失的日期和降水量数据。
3. 将 `PRECTOTCORR` 降水量字段转换为 `log1p(PRECTOTCORR)` 作为回归标签。
4. 构建日期索引并保存处理后的 Parquet 数据到 `/content/weather_processed`。
5. 使用 PyTorch 和 Transformers 中的 Qwen3 组件搭建降水量回归模型。
6. 训练模型并保存最新 checkpoint 和最佳模型。
7. 从验证数据中抽样，加载最佳模型进行预测测试。

## 运行环境

推荐在 Google Colab 或具备 GPU 的 Python 环境中运行。

主要依赖：

- Python 3
- pandas
- numpy
- dask
- pyarrow
- scikit-learn
- torch
- transformers >= 4.51.0
- accelerate
- safetensors

Notebook 中已经包含依赖安装单元，例如：

```bash
pip install -U "transformers>=4.51.0" accelerate safetensors
pip install dask pandas numpy pyarrow scikit-learn torch
```

## 数据要求

Notebook 默认使用 Colab 路径：

- 原始训练数据：`/content/train-*.parquet`
- 处理后数据：`/content/weather_processed`
- 模型输出目录：`/content/qwen3_weather_regression`

原始数据中应包含以下类型字段：

- 日期字段：`Date`
- 降水量标签字段：`PRECTOTCORR`
- 经纬度字段：`Latitude`、`Longitude`
- 温度、湿度、气压、风速等天气特征字段

如果在本地运行，需要将 notebook 中的 `/content/...` 路径替换为本地实际路径。

## 使用方式

1. 打开 `aiappfull.ipynb`。
2. 准备符合字段要求的 Parquet 训练数据，并放到 notebook 中配置的输入路径。
3. 按顺序运行数据预处理单元，生成 `/content/weather_processed`。
4. 运行训练单元，模型会保存到 `/content/qwen3_weather_regression`。
5. 运行测试单元，加载 `best_model.pt` 并输出预测结果。

## 训练输出

训练过程会生成以下文件：

- `checkpoint_last.pt`：最近一次训练 checkpoint
- `best_model.pt`：验证集表现最好的模型
- `numeric_stats.json`：数值特征统计信息

默认输出目录为：

```text
/content/qwen3_weather_regression
```

## 注意事项

- 当前项目主要面向实验和 notebook 运行流程，还没有拆分为独立 Python 包。
- Notebook 中的默认路径适配 Google Colab。
- 大规模 Parquet 数据处理建议使用 GPU 或内存较充足的运行环境。
- 训练参数如 `BATCH_SIZE`、`NUM_EPOCHS`、`LEARNING_RATE` 可在 notebook 中按硬件资源调整。

## 仓库地址

```text
https://github.com/ZhuHuoChiMao/ai_rain
```
