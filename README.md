<a href="https://ifdian.net/a/Rabbit-Spec"><img src="https://img.shields.io/badge/Support-爱发电-orange.svg?style=flat-square&logo=afdian" alt="Support on Afdian"></a> <a href="https://t.me/RabbitSpec"><img src="https://img.shields.io/badge/Telegram-我的频道-26A5E4.svg?style=flat-square&logo=telegram&logoColor=white" alt="Telegram Channel"></a> <a href="https://space.bilibili.com/7135720"><img src="https://img.shields.io/badge/Bilibili-汤圆__Lyric-FB7299.svg?style=flat-square&logo=bilibili&logoColor=white" alt="Bilibili 汤圆_Lyric"></a>
<h1 align="center">ZTE-ModemFlow</h1>

<p align="center">
  专为中兴 ZX279133 光猫打磨的 Home Assistant 状态监控与自动对时方案
</p>

<p align="center">
<img src="https://raw.githubusercontent.com/Rabbit-Spec/ZTE-ModemFlow/main/IMG/1.PNG" width="300"></img>
<img src="https://raw.githubusercontent.com/Rabbit-Spec/ZTE-ModemFlow/main/IMG/2.PNG" width="300"></img>
</p>

光猫改成桥接塞进弱电箱之后，平时基本就是个“黑盒”——夏天弱电箱闷到多少度了？光纤收光有没有衰减？时间是不是又掉回 1970 年了？每次都得切网段或者登后台看一眼，实在麻烦。**ZTE-ModemFlow** 就是为了把中兴 **ZX279133** 光猫里的关键底牌直接摊在 Home Assistant 面板上。

## 为什么不用常规轮询？聊聊几个折腾出来的细节

光猫那颗小芯片本来性能就有限，要是每隔几十秒开五六个 Telnet 连接去查不同指标，监控还没看爽，光猫自己先卡死了。

所以 `zte_monitor.sh` 走的是**“单次握手、一把抓全”**的路子：每次轮询只建一条 Telnet 会话，一行命令连着把 `/proc/uptime`、`cpuusage`、`tempsensor`、`net/dev`、`meminfo` 和 `opticaltst -getpara` 全读出来就立刻退出。针对中兴终端窗口窄、长文本输出容易被硬生生截断换行的问题，脚本里用 `awk` 做了断行拼接和清洗，再落盘成原子替换的 `/config/shell/zte_data.json`，不会读出一半残缺数据。

顺便还解决了两个桥接党最头疼的痛点：
* **光功率与物理错包直读**：直接把 `opticaltst` 吐出来的原始数值换算成日常能看懂的接收光功率（`dBm`），同时盯着 `pon0` 的物理错误包（FEC），光纤弯折或者接头老化一眼就能抓到。
* **按需触发的智能对时**：桥接光猫断电重启必回退到 1970 年，但没必要每次采集都重复写系统时钟。脚本会先看一眼 `uptime`——只有发现光猫**刚启动不到 10 分钟（`< 600s`）**时，才会自动补发一次 `date -s` 把北京时间写进去；平时稳定运行期间直接跳过对时，尽量少打扰光猫。

前端配了专门给手机小屏调过间距的 **Mushroom Glass** 冰霜毛玻璃主题，明暗模式都能自适应，还留了一个远程重启光猫的脚本入口以备不时之需。

## 📂 仓库里有什么

```text
├── spec/
│   └── install.sh                 # 一键安装脚本（拉取配置并完成环境初始化）
├── packages/
│   └── zte_modemflow.yaml         # Package 方式集成的传感器与模板配置
├── conf/
│   ├── configuration.yaml         # 拆分式传感器与数据库精简参考配置
│   └── automations.yaml           # 定时触发采集脚本的自动化配置
├── dashboards/
│   ├── dashboard.yaml             # 标准版 Mushroom + Mini-Graph 仪表盘代码
│   └── dashboard_adaptive.yaml    # 自适应布局仪表盘代码
├── scripts/
│   ├── zte_monitor.sh             # 核心采集、光功率换算与开机自动对时脚本
│   └── reboot_modem.sh            # 远程重启光猫触发脚本
└── themes/
    └── mushroom-glass.yaml        # 明暗双模式毛玻璃主题
```

## 🧩 准备工作：装好 3 个 HACS 前端组件

导面板之前，先确认你的 **HACS 商店**里已经装了这三个前端卡片：
1. **Mushroom**（卡片主体排版）
2. **Mini-Graph-Card**（温度、负载趋势折线）
3. **Card-mod**（高斯模糊毛玻璃底色）

## 🚀 快速上手

### 1. 一键拉取部署
打开 Home Assistant 的终端（Terminal & SSH 插件），直接复制下面这行命令运行（首次执行如果容器里缺 `expect`、`jq` 等依赖，脚本也会自动用 `apk` 补齐）：

```bash
curl -sSL https://raw.githubusercontent.com/Rabbit-Spec/ZTE-ModemFlow/main/spec/install.sh | sh
```
> **注意**：脚本里默认按光猫地址 `192.168.1.1`、Telnet 账号 `root`、密码 `Zte521` 连接；如果你改过光猫 IP 或超密/Telnet 密码，装完记得去脚本里改成自己的。

### 2. 启用毛玻璃主题
进 Home Assistant 个人资料页，把主题切换为 **Mushroom Glass**。

### 3. 导入仪表盘卡片
新建一个仪表盘页面，打开右上角代码编辑器，把 `dashboards/dashboard.yaml`（或 `dashboard_adaptive.yaml`）里的内容贴进去保存即可。

## 📊 核心监控项速览

| 指标 | 实际作用 | 数据来源与处理逻辑 |
| :--- | :--- | :--- |
| **接收光功率** | 判断入户光纤衰减是否正常（通常 `-8 ~ -25 dBm` 较健康） | 解析 `opticaltst -getpara` 并换算为 `dBm` |
| **CPU / 实时温度** | 观察弱电箱散热与光猫转发压力 | 读取 `/proc/cpuusage` 与 `/proc/tempsensor` |
| **可用内存占比** | 排查长期不重启是否有内存吃紧 | 读取 `/proc/meminfo`（缺失 `MemAvailable` 时自动叠加 `Free + Buffers + Cached`） |
| **PON 错误包 & 延迟** | 抓物理层误码与局域网响应耗时 | 统计 `pon0` 错误帧 + 本地 HTTP 握手毫秒级测速 |

## ⚠️ 安全提醒
* 光猫需提前开启 **Telnet 权限**，并且确保 Home Assistant 所在网段能直接访问到光猫管理 IP（旁路由或二级路由环境下注意配好静态路由/防火墙转发）。
* 脚本内包含明文 Telnet 登录交互，仅供家庭内网使用，**切勿将光猫 Telnet 端口映射或暴露到公网**。

---

### 📢 Telegram 频道

想第一时间获取 ZTE-ModemFlow 的更新通知，欢迎订阅频道。  
👉 [点击加入 Telegram 频道](https://t.me/RabbitSpec)

### ☕ 赞助与支持

如果你觉得 **Rabbit-Spec** 的「ZTE-ModemFlow」项目对你有帮助，欢迎请我喝杯咖啡。  
👉 [点击前往爱发电支持我](https://ifdian.net/a/Rabbit-Spec)

---

## 我用的机场
**我用着好用不代表你用着也好用，如果想要入手的话，建议先买一个月体验一下。任何机场都有跑路的可能。**<br>
> **「Nexitally」:** [佩奇家主站，一家全线中转线路的高端机场，延迟低速度快。](https://nxonearth.com/signupbyemail.aspx?MemberCode=0b532ff85dda43e595fb1ae17843ae6d20211110231626) <br>

> **「肯の机」:** [三网优化高端直连机场，直连机场天花板，支持协议丰富。](https://kendeji.io/#/auth?invite=uuYIpWNi) <br>

> **「TAG」:** [目前共有90+个国家地区节点，覆盖范围目前是机场里最广的。](482469.l49.net) <br>

---
