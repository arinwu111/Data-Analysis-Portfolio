# 任务作业：上市公司财务特征分析

【标题】：上市公司财务特征与股权结构分析_基于CSMAR面板数据

## 1. 项目结构与说明

本项目包含了基于 CSMAR (国泰安) 数据库的 2000-2024 年中国上市公司财务与股权特征的实证清洗与分析代码。

* `data_raw/`：存放从 CSMAR 下载的 7 个原始 `.zip` 解压后的底层文件夹。
* `data_clean/`：存放经过 Python 清洗、合并、变量计算后生成的面板数据 `01_clean_data.csv`。
* `output/`：存放任务代码自动导出的描述性统计表、时序趋势图、行业加权报表及箱线图等分析结果。
* `codes/`：留空（全部核心代码已整合至主目录的 Jupyter Notebook 中，以保证执行连贯性）。
* `01_data_clean.ipynb`：**[Step 1]** 数据清洗脚本。负责读取多张分年表、进行多键合并（超级 VLOOKUP）、财务比率计算及剔除异常年份。
* `02_EDA_analysis.ipynb`：**[Step 2]** 探索性分析脚本。依赖清洗后的数据，执行 1% 和 99% 缩尾处理，并完成任务 A-D 的全部表格导出与 Matplotlib/Seaborn 高质量绘图。

## 2. 代码运行环境与方法

* **运行环境**：Python 3.x, Jupyter Notebook / VS Code 
* **依赖库**：`pandas`, `numpy`, `matplotlib`, `seaborn`, `openpyxl`
* **运行顺序**：
    1. 请首先确保原始数据放置于 `data_raw/CSMAR/data_raw_zip/` 对应的子目录中。
    2. 按顺序点击运行 `01_data_clean.ipynb` 中的所有单元格，生成清洗后的面板数据。
    3. 运行 `02_EDA_analysis.ipynb` 获取各个任务的图表与报表输出。
* **特别说明**：代码已采用相对路径（`./...` 等），兼容 Mac 与 Windows 环境。Matplotlib 绘图配置了 Mac 默认的中文字体防乱码机制。

## 3. AI 工具辅助声明

在本次作业的“数据获取、清洗排障及图表绘制”环节，使用了大模型（Gemini ）作为辅助导师。AI 主要协助解决了 CSMAR 数据跨表合并的逻辑设计、Pandas 语法优化以及缩尾处理的实现。

