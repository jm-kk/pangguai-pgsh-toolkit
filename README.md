# 胖乖生活（qiekj）积分协议工具包

面向学习研究的第三方脚本集合：复刻 `胖乖生活` App（`com.qiekj.user`）的请求协议，提供
**短信登录 → 查 token/余额 → 每日签到 + 积分任务 → 接口探测 / 低风险逻辑自测** 的整套脚本。

> ⚠️ 非官方、与企鹅科技（qiekj）无任何隶属关系。
> 仅供个人学习与自有账号研究使用；使用可能触发风控（积分清零、封号），风险自负。
> 严禁用于他人账号、商业用途或任何违法场景。

## 目录

```
pangguai-pgsh-toolkit/
├─ src/
│  ├─ pgsh_login.py       # 短信验证码登录，换取 token
│  ├─ pgsh_verify.py      # 验证 token 是否有效 + 读余额/积分
│  ├─ pgsh_points.py      # 签到、列任务、提交任务、打印跳转链接
│  ├─ pgsh_probe.py       # /task/list 参数探测 + /task/getTaskReward 探测
│  ├─ pgsh_h5_probe.py    # 积分 H5 活动接口探测（外卖/新人/抽奖等）
│  └─ pgsh_vuln_probe.py  # 低风险逻辑测试：重放 / 并发 / 参数注入
├─ docs/
│  ├─ protocol.md         # 协议、签名、接口清单
│  └─ findings.md         # 实测结论（哪些能刷、哪些不能、漏洞面）
├─ data/
│  ├─ tasks_v1.152.0.json # v1.152.0 全量任务定义（28 条）
│  └─ integral_h5_urls.txt# 从积分页 H5 bundle 提取的 184 个接口路径
├─ requirements.txt       # 仅标准库，无需第三方包
└─ LICENSE
```

## 快速开始

要求：Python 3.8+（只用标准库，无需 pip install）。

```bash
# 1) 发验证码（template=reg）
python src/pgsh_login.py send 13800000000
# 2) 填验证码，换 token（成功后写入 pgsh_token.txt）
python src/pgsh_login.py reg 13800000000 <验证码>
# 3) 验证 token / 看余额
python src/pgsh_verify.py
# 4) 每日签到
python src/pgsh_points.py signin
# 5) 列任务（supportPosition 0 / 1 / 4）
python src/pgsh_points.py tasks 1
# 6) 提交可做的任务（20s 间隔，防 405）
python src/pgsh_points.py do 1
```

`pgsh_token.txt` 内容就是 token 一行；也可用环境变量 `PGSH_TOKEN` 传入。
**不要把 token 提交到 Git**（`.gitignore` 已排除）。

## 协议速记

- 域名：`https://userapi.qiekj.com`，`POST`，`application/x-www-form-urlencoded`
- 头：`Authorization: <token>`、`Version`、`channel: android_app`、`timestamp`、`sign`
- 签名公式：
  `sign = lower_hex(SHA256("appSecret=<SECRET>&channel=android_app&timestamp=<ts>&token=<token>&version=<ver>&<path>"))`
  （**实测服务端不校验 sign**，空串/乱填照样 200）
- **版本号是开关**：`Version: 1.152.0` 才返回全量任务；`1.60.3` 只有 4 条旧任务
- 任务列表：`/task/list`，参数 `supportPosition`
  - `0`：有赞商城 / 花呗 / 激励视频 等（11 条）
  - `1`：每周领 800 积分 / 小企鹅 / 美团券 等（15 条）
  - `4`：发帖送硬币 / 邀请好友（2 条）
- 签到：`/signin/doUserSignIn`（`activityId=600001`）
- 提交任务：`/task/completed`（`taskCode`）
- 领奖：`/task/getTaskReward`；`/task/queryByType`；`/task/queryAsyncReward`

## 实测要点（详见 docs/findings.md）

- 能直接拿的：`605` / `603` / `636` / `7` 类任务 `POST /task/completed` 即成功（不校验真实行为）
- 硬校验：`638` 视频（需广告 SDK 回传）、`600/650/654/656`（需真实支付）、
  `604/627/643`（需真实跳转/活动参与）
- 无重放、无并发竞态、无参数注入、无重复领奖、无报错泄漏
- `/task/completed` 有 WAF 限速：连续 2~3 次回 `405`，隔 20s 可继续
- 积分 H5：`https://h5user.qiekj.com/integral/`（184 个接口，见 data/integral_h5_urls.txt）

## 说明

- 数据/接口可能随时被官方改动，脚本仅供学习参考。
- 本仓库不包含任何账号、token、短信验证码。
- 抖音/支付宝等第三方任务链接均为服务端下发的跳转串，脚本仅打印，不代做。

## License

MIT
