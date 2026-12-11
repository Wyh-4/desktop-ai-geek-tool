# 桌面级 AI 极客工具 · Desktop AI Geek Tool

> BYOK · 100% 本地运行 · 无边框暗色界面 · 下载即用，零环境配置

**这是一个想法分享仓库，不是成品代码。** 这里放的是技术选型与四阶段执行清单，一份"照着做就能落地"的蓝图。有异议直接开 Issue，不用客气。

## 想做的东西

想做一个有"桌面软件质感"的 AI 工具，通常卡在两件事：界面用原生技术写不出现在的观感，用 Web 技术写又要用户先装环境。"下载即用"和"高颜值"很难同时成立。

这里的取舍是：界面用 Web 技术栈（好看），逻辑用 Python（能干活），整体用 Electron 打包成一个安装包（用户不用装任何东西）。数据 100% 留在本地，模型用用户自己的 API Key——费用和数据都不经过任何服务器。

## 三层架构

```
┌─ Electron 主进程　容器层
│    无边框窗口、进程管理、静默拉起后端、读取端口
├─ React + Vite + Tailwind + shadcn/ui　界面层
│    Axios ──► http://127.0.0.1:<动态端口>/api
├─ FastAPI + Uvicorn　逻辑层
│    文件操作、if-else 规则判断、OpenAI SDK 调模型
└─ 上下两层只通过本地 HTTP 通信，端口动态选取
```

前端不碰系统能力，后端不碰界面渲染。这条边界是最不能妥协的地方。

## 技术栈

| 层级 | 选型 | 用户要装什么 |
| --- | --- | --- |
| 界面层 | React + Vite + Tailwind CSS + shadcn/ui | 不用 |
| 容器层 | Electron + electron-builder | 不用，自带 Chromium |
| 逻辑层 | Python 3.11+、FastAPI、Uvicorn | 不用 |
| 后端编译 | PyInstaller（或 Nuitka） | 不用 |
| AI 接口 | OpenAI SDK（改 base_url） | 只用自备 API Key |
| 配置 | 应用数据目录下的 JSON | 无感 |

## 四阶段

- [ ] **一 · 后端 API**：脱离界面能用 curl 跑通完整业务闭环
- [ ] **二 · 前端界面**：浏览器里能验证全部功能，暗色主题与自绘标题栏一次做对
- [ ] **三 · 容器集成**：先起后端读到端口，再建窗口；后端没就绪时显示"引擎启动中"
- [ ] **四 · 打包发布**：安装包 + 便携包 + 更新日志，README 开篇即"下载可用"

## 完整方案

- [中文](docs/design.zh.md) · [English](docs/design.en.md)
- 原始文档：[docs/source/](docs/source/)

## License

[MIT](LICENSE)
