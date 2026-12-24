# AutoDL 抢卡台（autodl-sniper）

单文件网页工具：实时监控 [AutoDL 算力市场](https://www.autodl.com/market/list)，可多选显卡型号，任一选中型号有货时自动创建实例；也可关闭自动创建，只显示当前有货的机器。

- 页面文件：`index.html`（约 92 KB，HTML + CSS + JS 全部内联，无构建、无后端、无第三方依赖）
- 纯前端直连 AutoDL 官方接口（已确认两个域名均返回 `access-control-allow-origin: *`，浏览器 `http://` 和 `file://` 打开都能直接请求）

## 打开方式

方式一（推荐）：直接双击 `index.html`，或把它拖进浏览器。

方式二：本地起一个静态服务，例如在 `autodl-sniper/` 目录执行：

```bash
python3 -m http.server 8787
# 浏览器访问 http://127.0.0.1:8787/index.html
```

演示模式（不连接 AutoDL、不消耗任何费用，数据为模拟）：在地址后面加 `?demo=1`，或点击页面里的「没有 Token？先用演示数据看看 →」。

## 使用流程

1. **连接 Token**：本页需要 **AutoDL 网页登录 Token**（市场列表与网页下单接口只认它；控制台的「开发者 Token」只能调用官方开放 API 如查余额，**不能拉市场、不能下单**）。
   - 获取方式：在已登录的浏览器打开 `https://www.autodl.com`（或控制台任意页面）→ 按 F12 打开开发者工具 → Console → 运行 `copy(localStorage.getItem('token'))` 回车（页面底部也有「复制获取指令」按钮可直接复制这条命令）→ 回到本页粘贴 → 点「验证并连接」。也可在 Application/应用 → Local Storage → `https://www.autodl.com` → 复制 `token` 的值。
   - Token 只保存在当前浏览器的 `localStorage`（键名 `adl.token`），不会上传到任何第三方服务器。
   - 页面会依次尝试 `https://www.autodl.com` 和 `https://api.autodl.com` 两个 host，哪个可用就用哪个。
   - 网页登录 Token 约 60 天过期，重新登录 autodl.com 会签发新 Token 并使旧的失效；失效后重新复制即可。
   - 连接失败时点面板底部的「连接诊断」：它会检查粘贴内容的形态（长度、是否含空白/非 ASCII、是否带 `Bearer ` 前缀），并分别只读探测网页余额（`GET /api/v1/wallet`）、网页用户信息、两个域名的市场接口（含 `AppVersion` 写法）以及官方余额接口（`POST /api/v1/dev/wallet/balance`）。诊断会直接判断：市场接口通过 = 网页 Token 可用；只有余额/开发者接口通过 = 这是开发者 Token，需要改用网页登录 Token。所有结果都不会显示 Token 本身。
2. **选择计费方式**：按量（`/时`）、包日（`/日`）、包周（`/周`）、包月（`/月`）。切换后型号价格、有货机器列表和时长上限（1–6 天 / 1–3 周 / 1–12 月）都会同步刷新。
3. **多选显卡类型**：在「显卡类型」卡片里点击选中一个或多个型号（标有卡数和最低单价），支持「全选 / 清空」。「当前有货机器」列表会同步按所选型号、每实例 GPU 数量和地区限制筛选。
4. **选择是否自动创建**：
   - 开关关闭（默认）：只显示有货机器，不调用任何下单接口。
   - 开关开启：每 2.5–3 秒轮询市场，任一选中型号出现空闲机器且满足条件（GPU 数量、地区限制）即触发创建。
5. **自动创建设置**（右侧 / 手机端在型号下方）：
   - 成功后停止（实例数，默认 1，达到后自动关闭自动创建）
   - 每实例 GPU 数量（1–8）
   - 数据盘扩容（GB）
   - 基础镜像下拉（连接后从 `/api/v1/image/all` 加载）或手填自定义镜像 UUID（手填优先）
   - 实例名称、地区限制（折叠）
6. **真实下单开关**（默认关闭 = 试运行）：
   - 关闭时：命中只在日志和 Toast 提示「试运行命中…未真实下单」，同一型号 15 秒内只记一条（多个选中型号分别去重，可各记一条），不调用下单接口。
   - 打开时：需要选择或填写镜像，并二次确认；手动点「立即创建」同样会弹出确认框展示显卡 / 地区 / 机器 ID / 计费 / 数量 / 单价 / 数据盘扩容 / 预估 GPU 费用 / 实例名称 / 镜像，并校验余卡数量后才下单。
   - 自动创建 + 真实下单同时开启时，会再弹一次「开启真实自动创建？」确认框。

## 安全与费用说明

- 自动创建默认关闭；真实下单默认关闭（试运行，且不写入 `localStorage`，刷新页面后自动回到试运行）；成功后默认只创建 1 台即自动停止。
- 计费规则：按量创建后立即开始按小时计费；包日 / 包周 / 包月会先生成订单，再自动调用支付接口扣余额（若支付步骤异常或 Token 失效，日志会保留已生成的订单号以便手动支付）。
- 开启真实下单前，请先在试运行模式确认：计费方式、型号、地区、镜像 UUID、GPU 数量都正确。
- 建议第一次真实下单时把「成功后停止」设为 1，并在 AutoDL 控制台核对实例与扣费。
- 页面对 `AuthorizeFailed` 会停止轮询、关闭自动创建并提示重新粘贴 Token，不会反复用失效 Token 重试或重连后立即误下单。
- 浏览器 `localStorage` 键：`adl.token`（网页登录 Token）、`adl.host`、`adl.models`（选中的型号）、`adl.billing`、`adl.cfg`（不含 `realOrder`）。清除浏览器站点数据即可清掉；也可在页面 Token 面板里修改。
- 网页登录 Token 等同于 AutoDL 登录态，请只在本机浏览器里粘贴，不要发给他人或提交到公开仓库。
- 页面不含任何埋点或第三方脚本；Token 仅随请求发往 `api.autodl.com` / `www.autodl.com`。

## 用到的 AutoDL 接口（逆向 + 参考开源实现整理）

| 用途 | 方法与路径 | 备注 |
| --- | --- | --- |
| 市场列表 | `POST /api/v1/user/machine/list` | 需**网页登录 Token**（开发者 Token 会被拒）；请求体见 `machineListBody()` |
| 基础镜像 | `POST /api/v1/image/all` | 需网页登录 Token；树形，叶子 `label_name.i` 作为镜像值 |
| 网页余额 | `GET /api/v1/wallet` | 网页登录 Token 可用，`data.assets` 单位厘 |
| 官方余额 | `POST https://api.autodl.com/api/v1/dev/wallet/balance` | 开发者 Token 可用，`data.assets` 单位厘，页面除以 1000 |
| 按量创建 | `POST /api/v1/order/instance/create/payg` | 返回实例 UUID |
| 包时下订单 | `POST /api/v1/order/instance/create/prepay` | 返回订单 `uuid` |
| 订单支付 | `PUT /api/v1/order/pay` | body `{ order_uuid }` |

- 市场 `charge_type` 取值：`payg` / `daily` / `weekly` / `monthly`（包年 `yearly` 未做入口）。
- 价格换算：`current_price / 1000`（单位厘），会员价取 `machine_sku_info[].level_config` 中 `member_user.discounted_price`。
- 有货判定：`on_line` 正常、支持当前计费方式、`gpu_idle_num > 0`、`gpu_order_num > 0`、`max_instance_num > binding_instance_num`，且对应 sku 存在。
- 参考实现：[tcztzy/autodl-skill](https://github.com/tcztzy/autodl-skill)、[flatkey-ai/gpu-price-monitor](https://github.com/flatkey-ai/gpu-price-monitor)。

## 已验证 / 未验证

已实际验证：

- 390×844 手机视口和 1280×900 桌面视口的布局、无横向溢出、各卡片宽度正常（见 `../output/playwright/` 截图）。
- 演示模式（`?demo=1`）下：多选型号、切换计费方式与时长上限、试运行冷却去重、开启真实下单后清除冷却并自动创建到 1/1 自动停止、手动创建确认弹窗与支付流程、日志输出。
- 非演示模式无 Token 时不发任何请求；输入无效 Token 时真实请求 `api.autodl.com` 与 `www.autodl.com` 均返回 200 且 `access-control-allow-origin: *`，页面正确提示「Token 无效或已过期」，且不会把无效 Token 写入 `localStorage`。`http://` 与 `file://` 两种打开方式均验证通过。
- 用真实**开发者 Token** 实测（2026-12-24）：`POST https://api.autodl.com/api/v1/dev/wallet/balance` 返回 `Success`（余额正确），但 `POST /api/v1/user/machine/list` 在 `www.autodl.com` 与 `api.autodl.com` 均返回 `AuthorizeFailed`。由此确认市场/下单接口只认网页登录 Token；页面已改为该方式，并会在连接时识别开发者 Token 并给出明确提示。

未验证（缺少有效网页登录 Token，无法在生产环境实测）：

- 网页登录 Token 下的真实市场响应结构、镜像列表结构、余额字段是否与逆向结果完全一致（`GET /api/v1/wallet`、`/api/v1/user/detail` 的字段按前端 bundle 推断）。
- 真实下单 / 支付接口：`create/payg`、`create/prepay`、`PUT /order/pay` 的请求字段和响应结构均来自逆向与开源实现，未真实调用验证。其中：`price_info.num` 在 AutoDL 创建页 bundle 中取自 `gpuNum`（即 GPU 数量）；镜像字段在创建页用 `base_image_uuid`，开源客户端 `autodl-skill` 用 `image`，页面同时发送两者以兼容（未知字段是否被服务端忽略未验证）。
- 若 AutoDL 调整接口或字段，页面可能需要相应更新；真实下单前建议先用试运行核对，并在控制台确认结果。

## 自测与截图

以下为开发时的本地自测截图路径（截图文件未随仓库提交）：

- 手机端演示整页：`../output/playwright/mobile-demo-full.png`
- 桌面端演示整页：`../output/playwright/desktop-demo-full-2.png`
- 手机端 Token 初始页：`../output/playwright/mobile-token-initial.png`
- 手机端无效 Token 提示：`../output/playwright/mobile-token-invalid.png`
- 手机端连接诊断面板：`../output/playwright/mobile-token-diag.png`

调试提示：页面所有脚本包在 IIFE 中，不会污染全局变量；需要看状态时可通过 DOM（如 `#autoToggle.checked`、`#logList .log-msg`）读取。
