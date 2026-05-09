# 学习通任务提取桌面应用 — 设计文档

日期：2026-05-09

## 概述

一个 Windows 桌面小组件，自动登录学习通抓取全部课程任务（作业、考试、签到、讨论等），以独立小窗口形式展示。用户可以浏览、筛选、搜索任务，点击查看完整详情。绕过学习通官方 API，通过 Playwright 模拟浏览器行为抓取数据。

## 技术栈

- **后端**：Python + Flask（本地 HTTP 服务，端口 5099）
- **前端**：纯 HTML + CSS + 原生 JavaScript（单文件模板）
- **桌面窗口**：pywebview（创建原生桌面窗口，内嵌 WebView）
- **爬虫**：Playwright（无头/有头浏览器自动抓取）
- **存储**：JSON 文件（config.json 存登录态，cache.json 存任务数据）

## 架构

```
pywebview 桌面窗口
├── 前端 (index.html)
│   ├── 任务列表（左侧，320px）
│   ├── 筛选栏（顶部：按时间/课程/类型 + 搜索 + 刷新按钮）
│   └── 详情面板（右侧，点击任务后滑入）
│
│   ↕ HTTP localhost:5099
│
├── Flask 后端 (app.py)
│   ├── /api/tasks         获取任务列表（支持排序/筛选/搜索）
│   ├── /api/tasks/<id>    获取单个任务详情（按需抓取）
│   ├── /api/refresh       触发重新抓取
│   └── /api/status        返回当前状态
│
├── 爬虫引擎 (scraper.py)
│   ├── 登录学习通（账号密码 → Playwright → 获取 cookie）
│   └── 抓取任务（课程列表 → 逐个课程抓任务 → 按需深入详情）
│
├── 缓存管理 (cache.py)
│   ├── config.json  账号、密码、cookie
│   └── cache.json   任务数据缓存
│
└── 配置文件
    ├── config.json
    └── cache.json
```

## 数据流

1. **启动** → 加载 config.json，检查 cookie 有效性
2. **cookie 有效** → 直接加载 cache.json 显示缓存数据
3. **cookie 无效** → Playwright 自动登录 → 保存 cookie → 全量抓取任务列表 → 写入 cache.json → 前端渲染
4. **用户点刷新** → Playwright 重新抓取任务列表（只抓列表层）→ 更新 cache.json
5. **用户点任务** → 优先从缓存返回详情，缓存未命中则实时抓取该任务详情页

## 前端设计

- 窗口默认 900×600px，可拖拽调整大小
- 自定义标题栏（最小化/最大化/关闭）
- 左侧任务列表：320px 宽，每行一个任务卡片（显示标题、课程、截止时间、状态）
- 截止时间颜色：>3 天正常色、1-3 天橙色、<1 天红色、已过期灰色+红标
- 右侧详情面板：名称、课程、老师、截止时间、状态、描述、附件列表、提交记录、成绩
- 顶部筛选栏：按时间排序 / 按课程分组 / 按类型分组、搜索框、刷新按钮
- 浅色主题

## API 设计

| 方法 | 端点 | 参数 | 说明 |
|------|------|------|------|
| GET | /api/tasks | sort=deadline\|course\|type, filter=all\|pending\|done, search=关键词 | 获取任务列表 |
| GET | /api/tasks/\<id\> | - | 单个任务详情（按需抓取） |
| POST | /api/refresh | - | 触发重新抓取 |
| GET | /api/status | - | 登录状态、最后更新时间、缓存数量 |

## 爬虫策略

- Playwright headless 模式，模拟真实浏览器
- 登录页自动填账号密码，遇验证码截图提示用户手动输入
- 操作间隔随机 0.5-2 秒
- 列表层全量抓取，详情按需抓取（用户点击时才深入）
- 被拦截时弹出浏览器窗口让用户手动验证后继续

## 异常处理

| 场景 | 处理方式 |
|------|----------|
| 网络不通 / 学习通挂了 | Toast 提示，保留旧缓存展示 |
| 登录失败 | 弹出登录窗口让用户重新输入 |
| Cookie 过期 | 自动重新登录，失败则弹登录窗口 |
| 单个课程/任务抓取失败 | 跳过继续，标记"获取失败"，写 error.log |
| Playwright 崩溃 | 重启浏览器，最多 3 次 |
| config.json 损坏 | 重置，让用户重新登录 |
| pywebview 无法创建 | 降级为 webbrowser.open() 打开浏览器 |

错误日志写入本地 error.log。

## 文件结构

```
学习通任务提取软件/
├── app.py                  # 入口：Flask 启动 + pywebview 窗口
├── scraper.py              # Playwright 登录 & 抓取逻辑
├── cache.py                # JSON 配置与缓存读写
├── frontend/
│   └── index.html          # 完整前端 UI
├── config.json              # 账号/密码/cookie（用户配置）
├── cache.json               # 任务数据缓存（自动生成）
├── error.log                # 错误日志（自动生成）
├── requirements.txt         # Python 依赖
└── docs/
    └── superpowers/
        └── specs/
            └── 2026-05-09-xuexitong-task-extractor-design.md
```

## 测试策略

- `cache.py`：pytest 单元测试，临时文件，100% 覆盖
- `scraper.py` HTML 解析函数：预存样本 HTML，pytest 验证解析结果，核心函数 80%+
- Flask API：pytest + Flask test client，mock scraper 函数，所有端点覆盖
- 前端 UI：手动验证完整流程
- 爬虫整体：本地手动跑一次完整抓取作为冒烟测试
- Playwright 自动登录不做自动化测试（页面可能随时变化）

## 依赖

```
flask
pywebview
playwright
```
