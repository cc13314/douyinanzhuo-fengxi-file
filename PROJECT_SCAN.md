# 项目扫描报告：抖音安卓端接口逆向

> 扫描时间：2026-07-27  
> 扫描目录：`D:\OpenAI\douyin\4`（原目录名，新目录名 douyinanzhuo）

---

## 一、项目定位

| 项 | 内容 |
|----|------|
| 项目名称 | 抖音 APP/客户端接口目录服务 |
| 版本标签 | 热点/作品发布版 |
| 开发语言 | Go (后端) + Python (辅助脚本) |
| 项目类型 | 接口目录/文档服务（Swagger UI） |
| 核心价值 | 整合 Web/Mac/APK/真机多源接口，提供可查询的接口目录 |

---

## 二、技术栈

### 后端
- **语言**：Go
- **Web 框架**：标准库 net/http
- **文档**：Swagger 2.0
- **架构**：严格三层架构（Router → Service → Data）

### 辅助脚本
- **语言**：Python 3
- **用途**：目录构建、真机抓取、运行时解析、登录态导出、烟测

### 运行环境
- **操作系统**：Windows（开发）/ Linux（可部署）
- **依赖**：Go 1.21+，Python 3.8+
- **可选依赖**：ADB（真机抓取）、Root 权限安卓设备（动态验证）

---

## 三、目录结构分析

```
4/
├── bin/                           # 预编译二进制
│   └── douyin-app-catalog.exe    # Windows 可执行文件
│
├── docs/                          # Swagger UI 静态资源
│   ├── index.html
│   ├── swagger-ui-bundle.js
│   ├── swagger-ui.css
│   └── favicon*.png
│
├── exports/                       # 输出与证据目录（敏感，不公开）
│   ├── android/
│   │   └── com.ss.android.ugc.aweme-39.3.0-base.apk  # APK 样本
│   ├── dynamic-capture/           # 真机动态抓取证据
│   │   ├── 20260702-093706/       # 初始代理状态
│   │   ├── actions-20260702-094922/  # 动作运行时
│   │   ├── actions-20260702-095108/  # 带 ALOG 完整日志
│   │   ├── actions-20260702-095313/
│   │   ├── actions-20260702-095534/
│   │   ├── publish-20260702-104623/  # 作品发布证据
│   │   └── ai-search-20260702-114431/ # AI 搜索证据
│   ├── online-smoke.json          # 线上烟测结果
│   ├── source-scan.json           # 来源扫描统计
│   ├── swagger-docs*.png          # Swagger 截图
│   ├── web-app-overlap.md         # Web/App 接口重合分析
│   ├── collection-analysis-endpoints.md  # 采集重点接口清单
│   ├── android-apk-endpoints.json # APK 提取的接口列表
│   ├── android-auth.redacted.json # 脱敏登录态
│   ├── ai-search-evidence.md      # AI 搜索证据报告
│   └── douyin-publish-test.png    # 发布测试用中性图
│
├── internal/                      # Go 源码（三层架构）
│   ├── config/
│   │   └── config.go              # 配置
│   ├── data/
│   │   ├── catalog.go             # 数据访问
│   │   └── catalog.json           # ★ 核心：4021 条接口数据
│   ├── router/
│   │   ├── router.go              # 路由定义
│   │   └── swagger.go             # Swagger 处理
│   └── service/
│       └── catalog.go             # 业务逻辑
│
├── scripts/                       # Python 辅助脚本
│   ├── build_catalog.py           # ★ 构建/重建接口目录
│   ├── action_capture.py          # ★ 真机动作抓取（需 ADB + Root）
│   ├── dynamic_capture.py         # 动态抓取主脚本
│   ├── parse_dynamic_runtime.py   # 解析运行时输出
│   ├── export_android_auth.py     # 导出安卓登录态
│   └── smoke_test_online.py       # 线上接口烟测
│
├── .gitattributes
├── .gitignore
├── README.md                      # 项目说明
├── 二次开发说明.md                 # 开发文档
├── go.mod                         # Go 模块定义
├── main.go                        # 程序入口
├── 一键启动-抖音接口网页.bat       # Windows 启动脚本
└── 一键启动-抖音接口网页.lnk       # 快捷方式
```

---

## 四、核心模块分析

### 4.1 入口 main.go
- 初始化配置
- 加载内嵌的 catalog.json
- 注册路由
- 启动 HTTP 服务（默认 :8094）

### 4.2 数据层 (internal/data)
- `catalog.json` 是核心数据文件，包含所有接口定义
- 每条接口记录包含：路径、方法、分类、来源、参数、描述等
- 数据从五来源合并去重：Web、Mac/PC、APK、抓包、真机动态抓取

### 4.3 服务层 (internal/service)
- 接口列表查询（支持多维度过滤：category/protocol/source/same_with_web/q）
- 接口详情查询
- 统计计算
- Web vs App 接口重合对比

### 4.4 路由层 (internal/router)
- 标准 RESTful 路由
- Swagger UI 挂载在 `/docs/`
- Swagger JSON 在 `/docs/swagger.json`
- 统一 JSON 响应格式

---

## 五、动态抓取技术细节

### 5.1 环境要求
- 已 Root 的安卓设备
- ADB 调试已开启
- USB 连接
- 设备已安装抖音 v39.3.0 并登录

### 5.2 抓取流程
1. **前置准备**：记录设备代理状态、当前页面截图
2. **动作执行**：通过 ADB 发送 UI 操作指令（点击、滑动、输入）
3. **运行时拉取**：动作后等待几秒，拉取以下文件：
   - `/data/data/com.ss.android.ugc.aweme/` 下的 ALOG 日志目录
   - TTNet 配置与缓存
   - hostcache 域名缓存
   - `server.json` 服务端点配置
   - shared_prefs 配置
4. **日志获取**：通过 `adb logcat` 获取应用日志
5. **截图取证**：动作前后截图保存
6. **解析归类**：从 ALOG 和 TTNet 文件中提取接口路径，生成报告

### 5.3 ALOG 模块结构
抖音安卓端使用多模块日志系统，本次抓取到的模块包括：
- `ad_alog` - 广告模块
- `cj_alog` - 财经/电商模块
- `creative_tools` - 创作工具
- `ec_alog` - 电商模块
- `familiar_alog` - 熟人/关注模块
- `live_player_log` - 直播播放器
- `photos` - 图片/相册
- `pitaya` - 基础网络/火龙果SDK
- `privacy` - 隐私模块
- `push_sdk` - 推送SDK

---

## 六、接口数据统计详解

### 6.1 来源分布
| 来源 | 说明 | 接口数量 |
|------|------|----------|
| Web | 网页版接口 | ~200+ |
| Mac/PC | 桌面客户端 | ~500+ |
| APK 静态 | APK 字符串提取 | ~2000+ |
| 真机动态 | Root 真机运行时捕获 | 1467（规范化后） |
| 抓包补充 | 本地代理抓包 | ~300+ |
| **去重总计** | | **4021** |

### 6.2 业务模块统计（采集重点）
| 模块 | 数量 | 关键子模块 |
|------|------|-----------|
| 私信 IM | 253 | 会话列表、消息发送、已读、撤回、表情 |
| 店铺/POI | 170 | 店铺信息、POI详情、门店评价、优惠券 |
| 本地生活/团购 | 93 | 团购列表、商品详情、下单、核销 |
| 作品发布/创作 | 90 | 上传、编辑、特效、发布、草稿 |
| 商品详情 | 82 | 商品信息、SKU、评价、推荐 |
| 热点/热榜 | 82 | 热点榜、上升榜、娱乐榜、挑战 |
| AI 搜索 | 19 | AI 浮窗、对话、搜索建议、结果卡片 |

### 6.3 排除项
- 下单/支付类 18 条：仅做目录收录，不做动态抓取验证

---

## 七、与同目录其他项目的关系

```
D:\OpenAI\douyin\
├── 4/ (douyinanzhuo/)        ← 本项目（安卓 APP 端接口目录）
├── reverse/                   ← Web 端接口逆向（82 个接口 + a_bogus 签名）
├── xiangmu - 1/              ← 纯 Go SDK 服务端（对接已逆向的接口）
├── Windows-douyin/           ← Windows 客户端 CDP 自动化
├── douyin-mcp/                ← MCP 服务（Model Context Protocol）
├── douyin-mcp-http/           ← MCP HTTP 版本
├── douyincaiji/               ← Chrome 扩展（采集插件）
├── dy-console/                ← Web 控制台前端
├── native-pool/               ← 安卓设备池管理（Go）
├── 抓包/                       ← 网页端抓包记录与脚本
└── ...
```

### 数据流关系
1. `reverse/` 完成 Web 端逆向 → 输出 Web 接口文档
2. `4/` (本项目) 整合 Web/Mac/APK/真机 → 输出完整 App 接口目录
3. `xiangmu - 1/` 消费接口目录 → 构建可实际调用的 Go SDK + 服务

---

## 八、安全与风险评估

### 8.1 敏感内容识别
| 类型 | 位置 | 处理方式 |
|------|------|----------|
| APK 文件 | `exports/android/` | ❌ 不公开 |
| 登录态/Cookie | `exports/android-auth*.json`、根目录 `_dy_cookie_*.txt` | ❌ 不公开 |
| 真机日志（可能含设备信息） | `exports/dynamic-capture/*/ALOG/`、`logcat-*.txt` | ❌ 不公开 |
| 抓包数据 | `抓包/flows.jsonl`、根目录 `flows.jsonl` 相关 | ❌ 不公开 |
| 服务端源码 | `internal/`、`main.go`、`go.mod` | ❌ 不公开（本仓库仅文档） |
| 自动化脚本 | `scripts/*.py` | ❌ 不公开 |
| 预编译程序 | `bin/*.exe` | ❌ 不公开 |
| 设备Key/配置 | 根目录 `headed_devicekey.txt`、`.device_key` 等 | ❌ 不公开 |

### 8.2 已脱敏处理
- `android-auth.redacted.json` 已对敏感值做脱敏处理，但仍不适合公开
- 文档中所有接口路径仅作为技术研究示例，不含可直接调用的凭据

---

## 九、验证成果清单

### ✅ 已真机端到端验证
1. **点赞** - `/aweme/v1/commit/item/digg/`
2. **收藏** - `/aweme/v1/aweme/favorite/`
3. **关注** - `/aweme/v1/commit/follow/user/`
4. **评论发布** - `/aweme/v1/comment/publish/`（评论数 2055→2056 验证）
5. **作品发布** - 私密发布，使用中性测试图，验证发布成功提示
6. **AI 搜索** - 点击浮窗 → 输入查询 → 结果页，命中 9 条接口

### 📋 目录收录但未动态验证
- 私信 253 条
- 本地生活/团购 93 条
- 商品详情 82 条
- 店铺/POI 170 条
- 热点/热榜 82 条
- 其余创作类接口

---

## 十、本地运行说明（仅供参考，仓库不包含源码）

```powershell
# 如需本地运行，需要完整源码
cd D:\OpenAI\douyin\4

# 方式一：直接运行预编译程序
.\bin\douyin-app-catalog.exe

# 方式二：从源码运行
go run .

# 方式三：双击启动脚本
.\一键启动-抖音接口网页.bat

# 访问
# http://127.0.0.1:8094/docs/
```

---

*报告结束*
