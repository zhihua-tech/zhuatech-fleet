<div align="center">

## 导入核算台账并核对覆盖范围

入口：登录 /operations.html，打开「台账导入与校验」。本项目字段：记录编号、行程km、实际耗油L、基准L/100km、每L价格、偏差容限%。

1. 下载空白模板或填写示例。保存为 UTF-8 CSV，首行为表头，可重新排序。编号和数值务必按文本保存，日期用 YYYY-MM-DD，枚举用字段格式中列出的编码。最多 100 条，1 MiB。现有结果 CSV 与导入模板用途不同。
2. 仅追加会拒绝已有编号；按编号更新并新增会保留未提到的明细；替换全部可能移出旧记录。编号忽略大小写。点击「校验并预览」，核对新增、更新、相同与移出，查看调整前后值。有错误时可下载错误清单，修正原文件后再选取，整批不改动原表。
3. 涉及覆盖时先勾选确认。导入后执行核算；如已设基线可继续对照两期。仍在同一会话、未改变录入或核对日期时可撤销最近一次导入。切换账号、结束本次核算或刷新会清除预览和撤销缓存。

文件解析在当前浏览器完成，只有主动执行核算才向当前服务提交业务字段。此操作不向业务数据库写单，不执行审批或过账。导出文件需自行妥善保管。实现：[ledger-import.js](frontend/public/ledger-import.js)。

## 单程油耗偏差与补给成本复核 · 两期差异复核

**共用电脑交接：** 点击「结束本次核算」清除本页凭据、输入、基线和结果。接口返回 401 或 403 时也会清除。此操作不退出原业务系统；交接前请另行退出原系统并妥善处理已下载文件。

登录 [专项业务核算](/operations.html)，核算后点击「设为基线」，调整本期明细或日期，重新核算并点击「对照两期」。同一编号忽略大小写，按结论定位恶化、改善及持续异常，展开指标即可核对基准耗油L、耗油偏差%、计划油费、实际油费。支持按变化类型筛选、导出带原值和新值的 CSV。缺失不等于整改完成，改善也可能仍待复核。

登录后 POST `/api/operations-review/movement`，提交 `{"baseline":原核算输入,"current":本期核算输入}`（两份均使用 evaluate 的请求格式，整体 256 KiB 及原解析预算）。服务端独立重算，不接受外部指定结论；无审批或业务写入。页面基线只在本次会话中暂存，重新加载后清除。

**追溯录入变化：** 对照两期时，可按编号、核算变化、录入变化联合筛选。录入对照按编号匹配，数值按十进制比较，1.00 与 1 视为相同。核对日期单列，新增和缺失不推算输入差值。CSV 按当前筛选分别列出输入和输出，差值为本期减基线。指标未变化不代表原始输入相同。

## 本次升级：单程油耗偏差与补给成本复核

按距离和车型基准计算计划耗油与成本，区分无有效基准和超过输入容差的偏差。

新增已认证的结构化录入工作台（`/operations.html`），支持批量核算、逐条结果依据、分级复核和CSV/完整JSON导出。结果由真实后端算法计算，不是预置演示数字。所有数值精确传递，不调用外部模型。

这是**只读核算**：不写库、不审批、不自动执行财务、签署、销毁或设备控制。输入条件满足不是执行授权。[算法、输入边界与接口说明](docs/OPERATIONS-REVIEW.md)。

# ZhuaTech FLEET · 知华车队运营管理平台

[简体中文](README.md) | [English](README.en.md)

面向车辆、司机、任务、油耗与维保的前后端分离社区源码项目

[官网](https://www.zhuatech.cn/) · [功能地图](#功能地图) · [快速启动](#快速启动) · [使用许可](#使用许可) · [定制咨询](#定制咨询)

</div>

> 版权所有 © 2026 上海如静知华信息科技有限公司。项目仅限个人非商业学习、研究与技术交流；商用、企业内部生产使用、SaaS、交付或二次开发服务均须取得书面授权。

## 一眼了解项目

ZhuaTech FLEET 是知华科技推出的车队运营管理系统社区源码版。首版以“运营态势—协同事项—移动执行—风险评估”为主线，把管理者的全局视角和一线人员的移动工作台放在同一套业务模型中。项目采用 Java 21、Spring Boot、Vue 3 与 MySQL，可作为前后端分离、权限控制、运营看板和移动适配的学习样例。

![FLEET 管理端运营总览](docs/images/fleet-admin-dashboard.png)

<p align="center"><em>管理端：车辆、任务、油耗和维保事项的统一运营视图</em></p>

![FLEET 移动工作台](docs/images/fleet-mobile-workbench.png)

<p align="center"><em>用户端：面向运营人员与调度与司机协同团队的移动工作台</em></p>

## 功能地图

| 使用角色 | 已实现能力 | 典型价值 |
| --- | --- | --- |
| 运营管理者 | 核心指标、流程进度、重点事项、健康度评估 | 快速发现资源与时效风险 |
| 车队协同人员 | 待办列表、优先级、责任团队、快捷工作入口 | 减少跨团队沟通遗漏 |
| 系统管理员 | 管理/操作员权限隔离、接口鉴权、数据初始化 | 提供可继续扩展的安全基线 |
| 移动用户 | 响应式 H5 工作台、事项查看、异常上报入口 | 支持司机移动作业场景 |

后端还提供运营风险评估接口，结合积压、延期、关键事项、容量利用率与数据完整度给出分级结果和行动建议。该结果仅用于软件学习演示，不替代企业正式风控与业务决策。

## 新增：车辆派车就绪度评估

派车规则同时校验计划载重、车辆核定容量、驾驶员工时、车辆健康、到期维保和冷链保障，返回装载率、风险分数及 `READY / REVIEW / BLOCK` 决策，便于调度员在任务下发前发现车辆与人员约束冲突。

接口：`POST /api/admin/dispatch-readiness`。

## 技术结构

```text
zhuatech-fleet/
├── backend/       Spring Boot 4 / Java 21 / Spring Security / JPA
├── frontend/      Vue 3 / Vite / 响应式管理端与 H5
├── docs/          架构、接口与项目截图
├── compose.yaml   MySQL、后端、前端一键编排
└── LICENSE        知华科技个人非商业社区源码许可
```

## 快速启动

环境建议：JDK 21、Maven 3.9+、Node.js 22+、MySQL 8.4+；也可直接使用 Docker Compose。

```bash
cp .env.example .env
docker compose up --build
```

启动后访问 `http://localhost:8090`。本地演示管理账号为 `admin / admin123`，操作员账号为 `operator / operator123`。这些仅是开发默认值，任何联网或生产环境都必须通过环境变量替换，并增加企业级身份认证、审计与数据脱敏。

单独启动开发环境：

```bash
cd backend && mvn spring-boot:run
cd frontend && npm install && npm run dev
```

接口示例：

```bash
curl -u admin:admin123 http://localhost:8080/api/admin/dashboard
curl -u admin:admin123 -H 'Content-Type: application/json' \
  -d '{"backlog":18,"delayedItems":3,"criticalItems":1,"capacityUtilization":91,"dataCompleteness":86}' \
  http://localhost:8080/api/admin/risk-assessment
```

更多信息见 [接口说明](docs/API.md) 与 [架构说明](docs/ARCHITECTURE.md)。

## 使用许可

本项目采用 **ZhuaTech Community Source License 1.0（个人非商业版）**，不是 OSI 认可的开源许可证。

- 可以：个人学习、研究、技术交流、非商业修改。
- 不可以：企业内部生产使用、商业部署、SaaS、收费下载、外包交付、售卖、投标、品牌替换或任何直接/间接获利行为。
- 需要商业使用、生产部署或深度开发定制时，必须先取得上海如静知华信息科技有限公司书面授权。

详情以 [LICENSE](LICENSE) 为准。

## 定制咨询

知华科技（上海如静知华信息科技有限公司）提供企业数字化、软件项目外包、系统集成、私有化部署和深度定制服务。

- 官方网站：[https://www.zhuatech.cn/](https://www.zhuatech.cn/)
- 商业授权与深度定制：可通过官网联系，也可扫描下方任一微信二维码咨询。

<p align="center">
  <img src="docs/images/zhuatech-wechat-consulting.png" alt="知华科技微信咨询二维码一" width="260" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="docs/images/zhuatech-wechat-consulting-2.png" alt="知华科技微信咨询二维码二" width="260" />
</p>

## 安全与贡献

本仓库不包含真实业务数据、真实生产接口凭据或生产配置。请勿提交个人隐私与业务敏感信息、访问令牌、私钥或真实业务数据。安全问题请按 [SECURITY.md](SECURITY.md) 私下报告；参与开发前请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。

关键词：知华科技 FLEET、车队管理系统、车辆运营管理、运输调度平台、Java 车队系统、Spring Boot FLEET、Vue 企业管理系统、上海软件定制开发。

## 出车维保门禁

新增 `POST /api/fleet/insights/trip-maintenance-gate`。发车前综合车辆里程、保养周期、计划行程、故障告警、制动与轮胎状态进行判定，输出 `READY`、`SERVICE_SOON` 或 `BLOCK_DISPATCH`，让调度员能够提前识别途中超保和关键安全风险。

## 企业级人车合规发车门禁

新增 `POST /api/enterprise/fleet/driver-vehicle-compliance`，覆盖证照、准驾车型、驾驶时长、酒精检测、车辆检查、保险、载重和路线应急保障，输出 `CLEARED / REVIEW / BLOCKED`。详见 [人车合规说明](docs/ENTERPRISE_DRIVER_VEHICLE_COMPLIANCE.md)。
