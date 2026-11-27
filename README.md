# Warehouse Workflow Rebuild

## 1. 项目定位与核心架构

Warehouse Workflow Rebuild 是库存作业链的本地合成演示，覆盖导出、库管问答、写入预检、人工确认和失败恢复。浏览器只访问 Java 服务。Java 负责身份、任务状态、库存和审计，Python 提供合成导出与查询编排，Vue 工作台提供人工核验入口。

~~~mermaid
flowchart LR
  W[Vue 工作台] -->|会话和人工确认| J[Java API 状态机与事务]
  J -->|聊天和合成导出| R[Python FastAPI]
  R -->|固定规则| T[只读工具]
  R -->|开放问题| L[最多 5 轮 Function Calling]
  L --> T
  T -->|携带用户权限| J
  R -->|写意图| P[Java 预检和差异摘要]
  P -->|操作员凭证| W
  J --> DB[(文件型 H2)]
~~~

本仓库采用 MIT License，根目录 <code>LICENSE</code> 和原始版权声明保持不变。

技术栈为 Vue 3/Vite、Java 21/Spring Boot 3.3/JDBC、Python/FastAPI/httpx 和文件型 H2。四个固定只读查询取数与人工确认由 Java 服务提供。模型未配置或调用失败时，页面展示具体状态，并提供查询库存和任务记录入口。

## 2. 核心 AI Agent 与受控工程特性

- **规则优先，模型兜底**：高频库存、商品、任务和就绪命令直接路由到只读工具；规则命中不调用模型。未命中的开放问题才进入最多 5 轮 Function Calling。
- **敏感写意图拦截**：同步库存、更新库存、重跑等写意图在模型循环之外进入只读预检，模型工具白名单不包含写接口。
- **凭证卡片联动**：预检返回变更明细、业务 <code>revision</code>、来源 SHA-256 摘要和 5 分钟绑定凭证；operator 可带入确认区，viewer 只读摘要。
- **确定性执行**：Java 服务端在执行时复核角色、来源摘要、业务版本、人工确认和幂等任务键，三态任务状态机保留失败与恢复记录。
- **数据与运行事实分离**：库存快照、最近任务和最近成功任务分别展示；旧数据、缺失 SKU、失败任务不会被自然语言推断覆盖。
- **重置演示基线**：工作台顶部一键恢复库存、任务与参考样本基线，同时递增业务版本并使旧预检凭证失效。

## 3. 演示阈值与生产阈值

本仓库是实习经验的独立公开演示，不是生产代码，也不复用公司内部参数。演示用 50% 是为了让合成数据下的预检可观察；生产实习项目的写入前统计熔断使用另一套口径。

| 维度 | 本仓库（演示） | 生产实习项目（简历口径） |
| --- | --- | --- |
| 总量波动 | 相对 3 个合成参考样本偏离 > 50%，标记需人工核实 | 同类型任务近 7 次，总量波动 > ±20%，拒绝写入 |
| 更新量 | 演示未实现 | 更新量 > max(近 7 次均值 × 3, 150)，拒绝写入 |
| 缺失 / 未匹配 | 输入校验覆盖缺失 SKU | 缺失、未匹配数量突变触发拒绝 |
| 参考数据 | 虚构夹具（origin=FIXTURE） | 生产历史任务统计 |
| 触发结果 | 预检标记需人工核实 | 拒绝写入 + 任务 fail + 告警卡 |

演示阈值写在 `Workflow.java` 的 `thresholdNote` 里；生产阈值不在本仓库复刻。评审或面试时请按产物区分：本仓库回答“演示怎么做”，简历回答“生产怎么做”。

## 4. 工作台界面截图

![库存作业工作台](docs/images/workbench.png)

![移动端库存作业工作台](docs/images/workbench-mobile.png)

![登录与角色选择](docs/images/login.png)

## 5. 核心源码导航

| 能力 | 核心源码 |
| --- | --- |
| FastAPI Agent 路由、工具 Schema 与 Function Calling | [fastapi-service/app/main.py](fastapi-service/app/main.py) |
| Java API、角色边界与预检入口 | [java-app/src/main/java/dev/portfolio/warehouse/Api.java](java-app/src/main/java/dev/portfolio/warehouse/Api.java) |
| 预检摘要、SHA-256、状态机、事务与重置 | [java-app/src/main/java/dev/portfolio/warehouse/Workflow.java](java-app/src/main/java/dev/portfolio/warehouse/Workflow.java) |
| 会话 JWT、operator/viewer 权限 | [java-app/src/main/java/dev/portfolio/warehouse/Auth.java](java-app/src/main/java/dev/portfolio/warehouse/Auth.java) |
| Java 调用 Python 合成导出 | [java-app/src/main/java/dev/portfolio/warehouse/ExportGateway.java](java-app/src/main/java/dev/portfolio/warehouse/ExportGateway.java) |
| Vue 3 工作台与预检带入 | [web-app/src/App.vue](web-app/src/App.vue) |
| 数据表、唯一任务键与审计模型 | [java-app/src/main/resources/schema.sql](java-app/src/main/resources/schema.sql) |
| 跨服务回归与浏览器验收 | [scripts/verify.py](scripts/verify.py)、[scripts/e2e.py](scripts/e2e.py)、[scripts/agent-upgrade-browser.py](scripts/agent-upgrade-browser.py) |

## 6. 本地快速启动与自动化验证命令

准备 JDK 21、Maven、Node.js/npm 和 Python。从仓库根目录启动，先构建 Vue，Maven 再把其产物打进 Java JAR。

~~~powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r fastapi-service/requirements.txt
npm --prefix web-app ci
npm --prefix web-app run build
mvn -f java-app/pom.xml package
.\scripts\start.ps1
~~~

默认浏览器入口为 <code>http://127.0.0.1:18080</code>，FastAPI 监听本机 <code>18081</code>。使用工作台的 operator/viewer 角色体验确认与只读链路，停止服务后保留默认的 H2 数据文件 <code>runtime/warehouse.mv.db</code>。需要试用开放问题时，在启动进程环境中设置 <code>LLM_API_KEY</code>，并按模型服务设置 <code>LLM_BASE_URL</code> 和 <code>LLM_MODEL</code>。固定查询无需模型。

浏览器测试使用 Python Playwright。首次执行前安装 Playwright 和 Chromium，浏览器测试在演示服务启动后运行。

~~~powershell
python -m pip install playwright
python -m playwright install chromium
python scripts/check_public.py
python scripts/verify.py
python scripts/browser_smoke.py
python scripts/agent-upgrade-browser.py
.\scripts\stop.ps1
~~~

完整设计见 [docs/architecture.md](docs/architecture.md)。
