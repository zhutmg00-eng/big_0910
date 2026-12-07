# 物流碳排放与减排情景决策助手

大学生创新训练项目原型。面向没有完善燃料台账的中小物流承运商，用于估算车队直接运营碳排放、测算新能源替换成本，并检索双碳政策原文。代码借助 AI 编程工具辅助完成。

## 主要功能

- **排放核算与批量导入**：覆盖 16 类常见车型，支持手工录入或上传 CSV 表格批量导入；常见列名与口语车型可自动映射并列出核对项。
- **不确定性与情景对比**：给出排放估算区间（P5 / P50 / P95），支持新能源替代、满载率提升等减排情景测算，并导出供货主参考的报告（PDF / 接口）。
- **可溯源政策问答**：解析本地政策文档（PDF / DOCX / HTML / Markdown / TXT），结合关键词与向量检索召回相关段落；回答附带来源文件与原文摘录，未配置大模型密钥时直接返回原文片段。

## 界面预览

![证据溯源](docs/screenshots/v04_证据溯源.png)

![不确定性分析](docs/screenshots/v04_不确定性分析.png)

## 验证与评测

- **车队排放对照**：基于 4 家快递企业公开披露数据（共覆盖 59,312 辆车，含 39,312 辆燃油车与 20,000 辆新能源车），四案例等权 MAPE 为 6.77%（按排放量加权 6.77%，单案例偏差 +1.59% ~ +9.94%），详见 `docs/derived_metrics.json`。
- **政策检索基准**：基于 38 份双碳政策文档（284 个文本块）与 40 道评测题，对比字面关键词、纯向量、BM25 及多路 RRF 混合检索效果，并通过自动化测试锁住对外数字口径与证据溯源约束。

## 使用边界

本项目为科研方法验证原型，不作为法定碳资产核算或履约依据。物流运输行业目前未纳入全国碳市场配额管理；新能源物流车当前仅按直接运营排放为零核算，未计入购电间接排放与全生命周期排放。

## 快速运行

环境要求：Python 3.10+。向量知识库为本地运行时产物，克隆后需先执行建库脚本。

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
Copy-Item .env.example .env

# 首次建库（会自动下载约 90MB 中文嵌入模型）
python scripts/ingest_policy_docs.py --force

# 运行测试
python -m pytest -q
```

分别在两个终端启动后端与前端：

```powershell
# 终端 1：后端（http://localhost:8000/docs）
python -m uvicorn src.api.main:app --reload --port 8000

# 终端 2：前端（http://localhost:8501）
python -m streamlit run src/ui/app.py
```

也可使用 Docker 启动：

```powershell
docker compose up --build
```

## 说明

开发阶段的交接文档与阶段记录已归档至 `docs/archive/`。
