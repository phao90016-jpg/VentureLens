# VentureLens · 初创企业经营潜力评估

使用 SEC Regulation Crowdfunding 公开年报，研究年轻企业的经营变化。四个入口连起数据清洗、企业画像、三维统计建模与时间验证。应用直接读取冻结的本地数据和模型参数，打开页面无需重新训练。可先看 [10 分钟答辩流程与实机截图](docs/interface_direction.md)。

**不预测倒闭、估值或融资成功，不输出投资评级。** 众筹申报企业不代表所有初创公司；申报终止与没有后续披露不等于失败。

## 启动页面

使用已启动的 Linux Docker 引擎和 Compose v2。在仓库根目录执行

```powershell
docker compose up --build -d --wait
```

打开 [http://localhost:8501](http://localhost:8501)。镜像自带冻结的真实数据和模型，启动后直接显示页面。首次构建需要下载基础镜像与 Python 依赖；后续启动使用本地镜像。

```powershell
docker compose ps            # 查看服务与健康状态
docker compose logs -f web   # 查看运行日志
docker compose stop         # 停止页面
docker compose up -d --wait  # 再次启动
```

本轮在 WSL Ubuntu 24.04 的 Docker Engine 上将端口设为 [8517](http://127.0.0.1:8517)。在 Windows PowerShell 的仓库根目录可用以下命令复现。首行只在 WSL 重启后引擎未运行且未启用 systemd 时需要。

```powershell
wsl.exe -d Ubuntu -u root -- sh -c 'docker info >/dev/null 2>&1 || (cd / && nohup dockerd >/var/log/venturelens-docker.log 2>&1 </dev/null &)'
wsl.exe -d Ubuntu -u root -- docker info
wsl.exe -d Ubuntu -u root -- env VENTURELENS_PORT=8517 docker compose up --build -d --wait
wsl.exe -d Ubuntu -u root -- docker compose ps
```

停止本次容器可执行 `wsl.exe -d Ubuntu -u root -- docker compose stop`。如果使用默认 8501 端口的 Docker Desktop，直接按前面的通用命令操作。

容器以普通用户运行，根文件系统只读，临时文件写入 `/tmp`。宿主机端口绑定本机回环地址。`.env`、下载缓存、Git目录和宿主虚拟环境均排除在构建上下文之外。

## 用 uv 开发与复现

依赖统一维护在 `pyproject.toml` 与 `uv.lock`；Python版本固定为3.13.7。默认安装应用与测试依赖，PDF生成和原件抽查通过 `pdf` extra 安装。

```powershell
uv sync --locked
uv run --frozen streamlit run code/app.py
```

分析和验证也从仓库根目录运行：

```powershell
uv run --frozen python code/venturelens_cli.py all --offline --from-source
uv run --frozen python code/rolling_validation.py
uv run --frozen pytest code/tests -q
uv run --frozen python code/venturelens_cli.py verify
uv run --frozen --extra pdf python code/venturelens_cli.py report
```

添加依赖使用 `uv add 包名`，测试依赖使用 `uv add --group dev 包名`。提交依赖调整时同时提交 `pyproject.toml` 和 `uv.lock`。锁文件检查：`uv lock --check`。

Docker构建按同一锁文件安装应用依赖；测试阶段可单独运行：

```powershell
docker build --target test -t venturelens:test .
```

## 数据获取及离线复现

唯一主数据来源：[SEC Crowdfunding Offerings Data Sets](https://www.sec.gov/data-research/sec-markets-data/crowdfunding-offerings-data-sets)。[官方字段字典](https://www.sec.gov/dera/data/crowdfund.pdf)、[年度报告说明](https://www.sec.gov/resources-small-businesses/small-business-compliance-guides/regulation-crowdfunding-guidance-issuers)。冻结日为2026-12-02；当时官方下载页最新季度为2026Q3，实际范围与缺失季度以 `data/manifest.json` 为准。

自动下载需要真实联系邮箱。将以下内容填写到环境变量，或仓库根目录被忽略的 `.env` 中；不要把真实邮箱写进代码或提交Git。

```powershell
$env:SEC_USER_AGENT = 'VentureLens 你自己的联系邮箱'
uv run --frozen python code/venturelens_cli.py download --start 2019Q1 --end 2026Q3
uv run --frozen python code/venturelens_cli.py prepare
uv run --frozen python code/venturelens_cli.py analyze
uv run --frozen python code/venturelens_cli.py train
uv run --frozen python code/venturelens_cli.py verify
```

程序解析官方页面中的真实ZIP链接，串行访问，间隔至少0.6秒，429/503及临时连接失败退避，403停止。ZIP保存在 `.cache/sec/`，只读不覆盖，记录来源、季度、字节、SHA256和获取时间。缓存优先；失败不生成模拟结果。

手工下载：从官方页面保存季度ZIP到 `.cache/sec/`，文件名保留 `2022q1_cf.zip` 一类季度标记，同季度只放一个原件，然后运行：

```powershell
uv run --frozen python code/venturelens_cli.py all --offline --start 2019Q1 --end 2026Q3
```

提交数据已经包含 `data/source/` 精简真实原始字段，无需联网或原始ZIP即可重建：

```powershell
uv run --frozen python code/venturelens_cli.py all --offline --from-source
```

`data/` 全部实际文件合计严格小于10,000,000 bytes；校验包含CSV、字典、manifest，ZIP体积不作为数据规模。完整ZIP、SEC附件、个人签名和详细地址不随作业分发。若将来扩展范围超限，CLI失败并要求缩小事先定义的季度范围后重新审计。

## 口径与模型

- 每行一个公司财年，CIK保持10位字符串。只用C-AR/C-AR/A；PERIOD为最近财年期末，不以申报年份冒充财年。
- 描述使用最新有效整条版本；预测使用首次可用整条版本。同键冲突隔离，撤回关联不明确时保守排除相关公司财年，不拼接不同版本字段。
- 初创主样本：财年期末年龄0–10年；UI支持0–5年和不限年龄。不可靠推测行业。
- 原始0、缺失、解析失败和异常分别统计。负利润保留，未核实的负营收/资产等隔离分析值。安全除法禁止无穷值，ROA和周转率用两期平均资产。
- 真正前瞻样本要求同CIK连续财年330–400天，下一期末晚于基线披露。训练标签须早于验证起点，验证标签须早于测试起点；按时间块purge，不随机打散面板。
- 拟合前输出可行性闸门。前瞻不足时显式采用报告内prior解释recent的回顾性方案，两期同时公开，不能称实时预测；备用不足则停止建模。
- OLS解释log1p营收；营收持平基准。L2 Logistic预测正净利润概率，训练盈利比例与本期盈利状态为基准；C和阈值仅用验证集确定。GLM参数推断单独标识，按CIK聚类稳健标准误。
- 两个主模型共用三个固定输入：log1p本期营收、log1p本期总资产、本期是否盈利。企业年龄仅用于0–10年样本定义和敏感性；特征按用户确认的精简方案确定，沿用原来的时间划分。精简前后的共同测试记录对照见 `artifacts/model_simplification_comparison.csv`，旧参数存档于 `previous_model_parameters.json`。
- 所有预处理仅用训练集。完整案例、训练中位数插补与缺失指示、训练1%/99%缩尾、年龄窗口和新企业留出敏感性分别报告。测试目标及误差不缩尾。无法完成的分析明确标记。
- 直接expm1反变换是条件几何尺度，不是美元条件均值。OR是优势比，不是概率倍数；相关不代表因果。

详细定义见 [方法](docs/methodology.md)、[数据审计](docs/data_audit.md)、[限制](docs/limitations.md)、[实际报告](docs/report.md)。数据更新后以重新生成的 CSV 为准。

## 四个入口

1. **数据探索** 提供样本漏斗、异常原值、版本和字段质量。选定财年、年龄、规模和盈亏后，切换经营、成长、财务结构或自定义点云。分布和相关性采用同一筛选，支持查看成对 N。
2. **企业研究** 默认展示 GoSun Inc.。按名称或 CIK 选企业，按期末选年报，查看经营轨迹、同年可比位置和首次披露时的模型估计。保留原始年报链接、企业 CSV 和后续观测。
3. **统计建模** 展示训练集特征、OLS 与 L2 Logistic 条件曲面。可切换样本和盈利条件，打开残差、决策边界或二维投影。实验室按首次申报加载营收、资产和净利润，情景只保存在当前会话。
4. **模型评估** 提供同样本基准、误差空间、校准与残差诊断、参数和区间、五项输入与三项输入对照，以及[额外滚动验证](docs/rolling_validation.md)。

三维图使用原生 WebGL，使用支持 WebGL 的浏览器。拖动旋转，滚轮缩放，悬停查看原始值，右上角工具栏支持重置相机和全屏。页面参数只影响展示。重算额外验证时单独运行 `uv run --frozen python code/rolling_validation.py`。重新准备数据和训练会更新正式产物，日常演示只需启动 Streamlit。

## 冻结快照的主要结果

截至 2026-12-02，31 季度共有 32,567 条申报，形成 4,971 个公司财年。初创范围含 2,568 家企业、4,350 个公司财年。有 1,375 条前瞻配对，时间剔除 499 条，按任务再排除不完整记录。

两个任务各测试 226 条，来自 219 家企业。OLS 的 log R² 为 0.7645，持平基准为 0.7305。模型美元 MAE 为 1,386,326，高于持平的 1,105,878。L2 的 ROC-AUC 为 0.6596，Brier 为 0.1056，常数概率基准 Brier 为 0.1187。阈值 0.20 时，模型与沿用盈利状态的混淆计数相同。精简对照单独使用 220 条共同记录。详见 [主指标](artifacts/model_metrics.csv) 和 [精简对照](artifacts/model_simplification_comparison.csv)。

## 目录与交付

`code/`为源码及离线测试；`data/source/`保留原字段与accession溯源，`data/processed/`为面板和最小模型样本；`artifacts/`存审计、划分、指标、参数JSON及图表数据；`docs/`存方法、限制、执行记录、报告和演示脚本。

课程要求的 GitHub/Gitee 发布由项目成员负责。已有答辩材料和视频素材见 [deliverables](deliverables/)，本轮未修改这些文件。旧媒体里的界面可能与当前网站不同。

正式报告为 `docs/report.pdf`，可通过report命令从当前正文和真实统计结果重新生成；逐页渲染检查记录见progress。

## 许可与来源限制

项目代码采用MIT许可，见LICENSE。[SEC官方FAQ](https://www.sec.gov/about/webmaster-frequently-asked-questions)说明政府创作及EDGAR公开申报内容可访问和再利用（核查2026-12-02）。本仓库只再分发必要财务和企业标识字段，不包含第三方附件或图库素材；MIT代码许可不自动覆盖第三方内容。SEC数据按原申报提供，不保证准确，不替代阅读原件；原件抽查状态见审计文件，不等同审计认证。
