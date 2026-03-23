# LOL 教练助手（Electron + Java）一页版开发任务清单

## 一、项目目标

开发一个 Windows 桌面应用，读取 LOL 本地数据，由 Java 服务输出推荐结果，Electron 前端负责展示：

- 当前对局信息
- 下一件装备推荐
- 候选装备
- 风险提示
- 悬浮窗提醒

## 二、技术方案拆分

### 前端

- Electron
- React
- Vite
- Zustand
- electron-store

### 后端

- Java 本地服务
- LOL 本地接口轮询
- 推荐引擎
- HTTP API

## 三、P0：必须先完成

### 1. 项目初始化

- [ ] 创建 Git 仓库
- [ ] 初始化 Electron + React + Vite 项目
- [ ] 初始化 Java 服务项目
- [ ] 约定目录结构
- [ ] 跑通前后端本地启动

### 2. Electron 基础能力

- [ ] 创建主窗口
- [ ] 创建 preload
- [ ] 关闭 `nodeIntegration`
- [ ] 开启 `contextIsolation`
- [ ] 配置基础 IPC
- [ ] 接入 `electron-store`
- [ ] 接入 `electron-log`

### 3. Java 本地服务基础能力

- [ ] 创建 Spring Boot 项目
- [ ] 封装 LOL 本地接口客户端
- [ ] 实现对局状态检测
- [ ] 实现当前对局数据读取
- [ ] 提供前端可调用 HTTP API

### 4. 前后端联调

- [ ] 前端请求 `GET /api/app/status`
- [ ] 前端请求 `GET /api/game/current`
- [ ] 前端请求 `GET /api/recommendation/current`
- [ ] 完成错误态处理
- [ ] 完成加载态处理

### 5. 主页面 MVP

- [ ] 搭建主页面布局
- [ ] 展示 LOL 连接状态
- [ ] 展示当前英雄 / 金币 / 等级
- [ ] 展示当前装备
- [ ] 展示敌方阵容
- [ ] 展示主推荐装备
- [ ] 展示候选装备
- [ ] 展示风险提示

### 6. 推荐引擎 MVP

- [ ] 定义推荐结果数据结构
- [ ] 支持主推荐 + 2 个候选
- [ ] 支持可购买小件计算
- [ ] 支持推荐理由标签
- [ ] 先支持 5~10 个常用英雄

## 四、P1：第一版可用能力

### 7. 悬浮窗

- [ ] 创建 `OverlayWindow`
- [ ] 支持 `alwaysOnTop`
- [ ] 支持透明背景
- [ ] 支持拖拽
- [ ] 支持缩放
- [ ] 支持显示 / 隐藏
- [ ] 展示下一件装备
- [ ] 展示可买小件
- [ ] 展示当前打法倾向

### 8. 设置页

- [ ] 是否启用悬浮窗
- [ ] 悬浮窗透明度
- [ ] 悬浮窗默认模式
- [ ] 是否锁定位置
- [ ] 是否在死亡时提醒
- [ ] 是否在回城时提醒
- [ ] 本地持久化保存

### 9. 托盘和应用行为

- [ ] 系统托盘
- [ ] 托盘菜单
- [ ] 关闭主窗口最小化到托盘
- [ ] 从托盘恢复主窗口
- [ ] 托盘控制悬浮窗显示 / 隐藏

### 10. 轮询与状态管理

- [ ] Zustand store 拆分
- [ ] `app.store`
- [ ] `game.store`
- [ ] `recommendation.store`
- [ ] `settings.store`
- [ ] `overlay.store`
- [ ] 实现 2~3 秒轮询更新

## 五、P2：体验增强

### 11. 提醒机制

- [ ] 死亡时提醒
- [ ] 回城时提醒
- [ ] 商店阶段提醒
- [ ] 推荐变化时提醒
- [ ] 同类提醒频率限制

### 12. 对局解释能力

- [ ] 推荐理由详情
- [ ] 风险提示详情
- [ ] 打法倾向说明
- [ ] 阵容标签展示

### 13. 打包发布

- [ ] 配置 `electron-builder`
- [ ] 生成 Windows 安装包
- [ ] 生成 portable 包
- [ ] 配置应用图标
- [ ] 配置安装后启动选项

## 六、P3：后续版本

### 14. 赛后复盘

- [ ] 保存对局记录
- [ ] 展示实际出装
- [ ] 展示推荐出装
- [ ] 展示差异分析

### 15. 通信升级

- [ ] 从 HTTP 轮询升级到 WebSocket
- [ ] 推送推荐变化
- [ ] 推送对局状态变化

### 16. 高级能力

- [ ] 快捷键显示 / 隐藏悬浮窗
- [ ] 开机自启动
- [ ] 历史记录页
- [ ] 英雄偏好配置

## 七、最小接口清单

### Java 服务提供

- `GET /api/app/status`
- `GET /api/game/current`
- `GET /api/recommendation/current`

### LOL 本地读取

- `/liveclientdata/allgamedata`
- `/liveclientdata/activeplayer`

## 八、适合 Codex 分批执行的任务

### 第一批

- [ ] 初始化 Electron 项目骨架
- [ ] 创建主窗口和 preload
- [ ] 创建 React 路由和主页面骨架
- [ ] 创建 Java Spring Boot 项目骨架
- [ ] 新增 `/api/app/status` 接口

### 第二批

- [ ] 对局页静态 UI
- [ ] 推荐卡片组件
- [ ] Zustand store 骨架
- [ ] Axios 请求封装
- [ ] LOL 本地接口客户端封装

### 第三批

- [ ] 悬浮窗窗口实现
- [ ] 悬浮窗 UI
- [ ] 设置页
- [ ] 托盘菜单
- [ ] `electron-store` 配置

## 九、第一阶段里程碑

满足以下条件即可认为 MVP 跑通：

- [ ] Electron 主窗口能打开
- [ ] Java 服务能启动
- [ ] 前端能拿到当前对局数据
- [ ] 页面能展示推荐装备
- [ ] 悬浮窗能显示主推荐

## 十、一句话执行顺序

先跑通 **“Java 返回推荐 -> Electron 页面展示 -> 悬浮窗显示”** 这条最短链路，再补设置、提醒、托盘。

## 十一、建议目录结构（落地实现时参考）

```text
league-coach/
├─ apps/
│  ├─ desktop/        # Electron + React + Vite
│  └─ service/        # Java Spring Boot
├─ packages/
│  ├─ shared-types/   # 前后端共享类型定义
│  └─ ui/             # 可复用 UI 组件
├─ docs/
│  └─ mvp-development-checklist.md
└─ README.md
```

## 十二、最短链路的推荐交付顺序

### Step 1：Java 服务先返回假数据

先实现一个固定响应版本的推荐接口，用于尽快验证前端链路：

- `GET /api/app/status`：返回服务在线状态与 LOL 连接状态
- `GET /api/game/current`：返回当前英雄、等级、金币、装备、敌方阵容
- `GET /api/recommendation/current`：返回主推荐、候选推荐、风险提示

### Step 2：Electron 页面先展示静态到动态数据

- 先完成首页布局
- 再接入请求层
- 再补 loading / empty / error 三种状态

### Step 3：Overlay 悬浮窗只展示核心信息

第一版悬浮窗建议只显示：

- 主推荐装备
- 当前可购买小件
- 一句风险提示

### Step 4：稳定后再接入真实 LOL 本地数据

- 先实现轮询
- 再处理未进入对局、读取失败、权限异常等边界情况
- 最后再接入推荐引擎规则细化
