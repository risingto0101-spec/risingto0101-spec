### 全栈开发 · 独立项目交付

把「每天手工重复的流程」做成「跑起来就不用管的系统」。

主要技术栈是 Python 和 TypeScript，偏好本地运行、数据自己掌握的产品形态。

---

## 技术栈

| | |
|---|---|
| **后端** | Python · Flask · FastAPI · SQLAlchemy · SQLite · Alembic |
| **前端** | TypeScript · React · Vite · Tailwind CSS |
| **工程** | PyInstaller 单文件分发 · 浏览器扩展 MV3 · pytest · Win7 兼容性审计 |

---

## 代表项目

### [Work-Life OS](https://github.com/risingto0101-spec/work-life-os)

> 本地优先的个人生活与工作管理系统，网页形态，用户无需安装任何运行时。

任务、日历、项目、复盘、AI 助手五个模块。几个自己比较满意的设计：

- **双空间隔离**：生活与工作各管各的数据，时间冲突能提示，但两边互相看不到内容
- **AI 只提建议**：13 类写操作必须用户逐条勾选才落库，避免模型误改数据
- **迁移不怕出错**：预检 → 试运行 → 整批原子提交 → 一键撤销

`React` · `TypeScript` · `FastAPI` · `SQLite`

### [AI 招聘平台](https://github.com/risingto0101-spec/ai-recruit-platform)

> 面向 HR 的简历流程自动化系统，交付形态是 Windows 单文件 EXE。

从简历下载监听、规则化命名归档、PDF / DOCX 正文解析，到岗位匹配打分与四维去重。为 Windows 7 环境做了专门的兼容性约束，并写了一个静态审计工具来防止「开发机能跑、客户机器打不开」。

`Python` · `Flask` · `SQLite` · `浏览器扩展`

---

## 我在意的三件事

- **数据归用户**：能本地跑就不上云，备份就是拷一个文件
- **AI 不越位**：涉及写操作时，人必须保留最终确认权
- **交付 ≥ 代码**：用户装不上、跑不起来，代码写得再漂亮也没用
