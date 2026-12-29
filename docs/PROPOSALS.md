# 提案与定夺记录

> **命名已定案（2026-11-26）**：用户定规矩「中文别名尽量取《山海经》中对应意义者」，并点选本项目别名 **建木**（《海内经》通天之木、众帝上下天地的通道，合代理 / 隧道本义），英文名 **angela-jianmu**。下方原三案（全家盒 / 铺路盒 / 百节箱）与主聊天短名单（通匣 / 万径 / 百通）均已作废，仅留档。同日用户扩令全部自有化项目别名一律按山海经更名，整套映射已定案（星轨→羲和、百工坊→倕、边关→开明、通译→歧舌、图志→五藏、橱窗→招摇、镜语→帝江、幕墙映画→烛龙、安渡→番禺、问猫→陆吾、毫厘→精卫、根据地→昆仑、英语陪读→青鸟），跨仓同步由主聊天统筹。
> 仓库本体改名（dukangalex/sing-box-1 → angela-jianmu）须在用户电脑窗口以本人登录态操作，与问猫仓库改名同批办理；改名后登记为自有化项目第 15 项并建每月 27 日维护 cron。

# 提案：命名与上游同步口径（待用户拍板，未执行）

日期：2026-11-26。仓库本体改名与标识替换均未执行，等拍板。

## 一、命名提案

现名 dukangalex/sing-box-1 只是 fork 占位名，且与 dukangalex/sing-box（SagerNet 官方内核 fork）只差后缀、极易混淆，必须改名脱钩。候选（按推荐序）：

### 方案 1（推荐）：angela-singbox-suite ／ 中文别名「全家盒」
- 理由：「全家桶」是上游的招牌叫法，别名换成自家的「全家盒」——盒对应 box、一盒装全套协议，意思不变、说法是自己的；与星轨（AngelaMihomo 客户端）正好一对：星轨管客户端导入使用，全家盒管服务端一键部署。
- 仓库名 angela-singbox-suite 与自有仓命名惯例一致（angela-link、angela-cinematic、angela-uxui）。

### 方案 2：angela-deploy-box ／ 中文别名「铺路盒」
- 理由：突出「部署」本职——把节点铺到服务器上；deploy-box 直白易懂。别名「铺路盒」取铺路搭桥之意，稍弱于方案 1 的对仗。

### 方案 3：angela-sb-toolkit ／ 中文别名「百节箱」
- 理由：toolkit 定位工具箱（脚本＋Docker＋订阅模板）；「百节箱」取多节多协议之意。缺点：sb 缩写辨识度低，新用户不易懂。

注：三个方案的仓库名都避开了与 dukangalex/sing-box 内核仓的混淆。拍板后执行顺序：先等用户电脑窗口用本人登录态在 GitHub 设置页改名（与问猫 angela-onu 改名同窗口一并办），再做仓内标识替换（README 标题、脚本内自引用 raw 链接改指自有仓、sb 快捷方式文案等），最后登记为自有化项目第 15 项并同步自有化项目空间 / Angela Lab / 工具清单 / TOOL_INDEX。

## 二、上游同步口径提案（建议，未建任何定时任务）

背景：上游约周更（v1.3.x 近乎每周一版），但变更以新协议适配、客户端订阅格式跟进、bug 修复为主；本仓是部署脚本，一旦跟版失误影响的是服务器上的真实节点，稳定性优先于新鲜度。

建议口径：

1. **纳入「自有化项目定时维护」月度错峰排班**，给本项目分配一个未占用日期（现有排班：5 百工坊、7 图志、8 安渡、12 镜语、15 通译、18 毫厘、20 边关、22 幕墙映画、25 绳墨、10 星轨；建议本项目排 **每月 27 日**，北京时间上午，与其他项目错开）。只提案、不在本轮建 cron，等主聊天 / 用户定夺后由主聊天统一建。
2. **月度维护动作**：对比上游当月 Release 与提交，逐条过三类才收编——① 安全修复（如私钥处理、校验类）优先收；② 与自家在用协议 / 客户端相关的 bug 修复按需收；③ 新协议、新客户端格式等功能新增，进候选台账，不自动收，等真实需求出现再收。
3. **收编门槛沿用总章程**：候选先入台账；收编须自有化落地（剥离物不回潮——重点盯上游新增的统计 / 推广 / 外发）、过自家基线复测（bash -n + shellcheck + 一次性容器冒烟）才算数。
4. **force_version 联动**：上游用 force_version 钉内核版本；自有化后内核版本跟随星轨（AngelaMihomo）的内核升级节奏，不单独追 sing-box 内核预发布版。
5. **例外通道**：上游出现安全级修复（如凭据处理漏洞）时不等月度排班，发现即报主聊天、由主聊天决定是否提前收编。

# 候选台账

## C-01 屏蔽中国大陆域名 + IP（2026-12-09 用户提出，参考 mack-a/v2ray-agent）

- **原功能做法**：mack-a 的 v2ray-agent 在服务端路由里把 geosite:cn 与 geoip:cn 指向 block（blackhole）出口——经代理进来的流量，目标属大陆域名或大陆 IP 的一律拒绝。用途是防节点被拿去回访大陆服务（风控、版权回程、服务商条款）。注意方向：这是**服务端屏蔽**，与客户端「绕过大陆走直连」正相反，别混淆。
- **sing-box 等价实现**：在 `03_route.json` 的 rules 里、sniff 之后注入一条 `{rule_set: [geosite-cn, geoip-cn], action: reject}`；rule_set 用 SagerNet/sing-geosite 官方 rule-set（geosite-cn.srs / geoip-cn.srs），复用脚本现有的 rule_set 存在性校验与 OpenAI 规则注入的同款模式，不新增下载通道。
- **施工条目（拍板后照此验收）**：
  1. 开关：安装时可选、已装菜单可开关，**默认关**（能力显式，默认不改变现有行为）；状态按既有配置变量方式持久化，重装/改协议不丢。
  2. 规则顺序：屏蔽规则置于 OpenAI 解锁规则与 08_custom_route 自定义分流之前（屏蔽优先于分流）。
  3. 待实测点：域名不在 geosite-cn、但解析到大陆 IP 的情形，geoip 命中依赖内核解析时机——基线复测须覆盖域名型、IP 直连型、解析型三类样例，以实测结论为准，不预设。
  4. 边界：只管经本机代理入站的出站目标；不改 DNS 服务器配置（DNS 侧拒绝另立候选，不在本期）。
  5. 许可证：v2ray-agent 为 GPL-3.0，与本仓同许可证；只借鉴功能设计、按 sing-box 语法自家实现，落地时 CREDITS 补致谢 mack-a/v2ray-agent。
- **状态**：**已实现并推送（2026-12-09 用户拍板「先做，我来试效果」）**。实现要点与实测结论：
  - 开关四通道：`--BLOCK_CN true` / 配置文件 `BLOCK_CN='true'` / 已装菜单第 9 项 / `sb -G`；Docker 版走环境变量 `BLOCK_CN=true`。状态由 03_route.json 内容探测持久化，改协议重生配置不丢；显式 false 优先于探测。
  - 规则形态：sniff → resolve（无条件，先解析再判 IP）→ reject(geosite-cn + geoip-cn)，排在 OpenAI 与自定义分流之前。
  - **实测修正一**：geoip-cn.srs 不在 sing-geosite 仓（404），正源是 **SagerNet/sing-geoip** 仓，已按此写死；geosite-* 仍走 sing-geosite。
  - **实测修正二**：不加 resolve 时「解析型」（域名不在 geosite-cn、解析到大陆 IP）不命中 geoip——已以本地内核实测证实并补 resolve 步骤，三类样例（域名型 / IP 直连型 / 解析型）全部实测被拒，境外域名对照正常放行（本地受控环境：sing-box 1.14.8 + 本地规则集文件 + 本地目标服务器，日志逐条核对）。
  - **正常使用保障**：默认关；开关切换走 jq 原子改配置 → sing-box check → SIGHUP 热加载，任一步失败自动回滚原配置；只拦命中目标，其余流量、订阅、Argo、WARP 均不受影响。已知残余风险：远程 rule_set 首次下载失败时内核拒绝启动（与既有 OpenAI 远程规则集同一机制，缓存建立后自动走缓存）。
  - 真机/服务器冒烟未做，等用户在其服务器试用反馈。

## 上游水位与跟进台账（2026-12-19 纳入上游同步制度）

制度正本 ~/workspace/dispatch/UPSTREAM-SYNC.md：上游与内核新版 7 天内检出评估入台账、安全项 48 小时；周度巡查 jianmu-upstream-weekly（每周二约 09:41 北京），吸收施工归每月 27 日月度维护批，过研究透门与基线复测。

### 水位表（2026-12-29 周度复核，有新版；初查 2026-12-19）

2026-12-29 复核（公开 GitHub API＋git ls-remote/clone 只读，未登录、未运行安装脚本；API 共享出口限流，compare 拿到一条后改 git 通道逐条核 diff）：fscarmen/sing-box main 已到 23979cb，相对上次水位 dfd84d7 新增 3 提交——3724235 v1.3.33（12-23，argo 临时隧道域名 watcher）、f1f77a2 v1.3.34（12-27，mihomo Naive 输出＋h2-reality Clash 传输修复＋Docker cert_200 续期守护）、23979cb（12-28，Naive 节点补 fingerprint/quic 字段）；其中 v1.3.33 已于 12-27 月度维护登记于 MAINTENANCE.md，本轮补入候选 U-08。SagerNet/sing-box 正式版 v1.14.12（12-28，release notes 仅 Fixes and improvements，无安全/破坏性声明）、预发布 v1.15.0-beta.7（12-28，NetBird endpoint 等）；beta.5（12-23）声明 WireGuard peers 的 allowed_ips 废弃、1.17 移除，我方两脚本 WARP endpoint 仍输出 allowed_ips（0.0.0.0/0+::/0），1.14/1.15 仍有效，跟踪见 U-06。fscarmen/client_template HEAD 仍 d33f5c2，模板未变，双栈修补锚点沿用 2026-12-13 实测结论，无需重下。TrustTunnel 在全家桶 HEAD 与内核 beta.5～beta.7 release notes 均无迹象，U-07 继续观察。新增候选 U-08～U-11，吸收仍归每月 27 日月度批（h2 传输修复为小步修复，建议提前排批，已报主聊天）。

2026-12-22 复核（公开 GitHub API＋git ls-remote 只读）：fscarmen/sing-box main 仍 dfd84d7（compare dfd84d7...main identical，0 新提交）；SagerNet/sing-box 正式版仍 v1.14.10、预发布仍 v1.15.0-beta.4，无新 release、无新增安全/破坏性项需评估；fscarmen/client_template HEAD 仍 d33f5c2（API 限流，git ls-remote 核实），模板未变，双栈修补锚点沿用 2026-12-13 实测结论；TrustTunnel 无新实证进展。候选 U-01～U-07 状态不变，吸收仍归每月 27 日月度批。

| 对象 | 我方基线 | 上游最新 | 差距 |
|---|---|---|---|
| fscarmen/sing-box 全家桶 | v1.3.31（fork 点 7190fd2，2026-11-26） | v1.3.34（2026-12-27）＋1 提交（23979cb，12-28） | 8 提交，见候选 U-01～U-05、U-08～U-10 |
| SagerNet/sing-box 内核 | 安装/升级自动取最新（含预发布，atom→API）；兜底钉版 1.15.0-alpha.13 | 正式版 v1.14.12（12-28）；预发布 v1.15.0-beta.7（12-28） | 无版本差（自动跟随）；兜底钉版为上游当时实测版，月度复核是否更新 |
| fscarmen/client_template | 双栈修补锚点对 2026-12-13 下载模板实测有效 | HEAD d33f5c2（2026-12-02） | 无差距；周度复核锚点 |

### 候选（2026-12-19 评估）

- **U-01 节点按真实监听端口排序**（8af62ed，11-27，功能/改进）：订阅节点按各协议真实端口升序、端口按选择顺序分配。我方现状：固定协议顺序。价值中（可预期性），风险：订阅生成面改动大（上游 diff 约 448 行，含 clash2 排序），须生成矩阵全量复测。建议：收，月度批。工作量中。状态：待评估施工。
- **U-02 Docker VMess 输出补 TLS/SNI**（e3a2f46，11-29，功能）：主脚本 v1.3.31 已有，Docker 侧补齐 parity。建议：收，小步。工作量小。状态：待评估施工。
- **U-03 卸载 fork 错误修复＋版本查询统一**（7733970，11-30，修复/改进）：nginx 停进程改 pidfile 优先（builtin 零 fork，防 LXC pids.max 吃紧时 fork EAGAIN 致卸载失败）、nginx worker 按容器核数封顶、wait_service_active 替代 sleep 猜测；版本查询 atom→API 我方已有，吸收时逐项 diff 核对；注释精简部分不收。建议：收（修复优先）。工作量中小。状态：待评估施工。
- **U-04 sb -d 修改 nginx 端口**（4ed061e，12-10，v1.3.32，功能）：隧道回源/订阅/WS 节点随端口同步，try/Json 隧道自动同步重启 argo、Token 隧道提示面板改、reload 失败回滚原端口。价值中高（Argo 用户）。注意：上游语言条目 217/219/220/221 与我方 E/C[216]（WARP 警告）编号相邻，吸收时重编号防撞。建议：收，月度批。工作量中。状态：待评估施工。
- **U-05 v2rayN ShadowTLS 单链合并**（dfd84d7，12-13，改进）：三条目（1-tls/2-ss/proxychain 占位）合并为单条目双 outbound detour 链，并补 brutal 参数。建议：收，小步。工作量小。状态：待评估施工。
- **U-06 内核 1.15 废弃项跟踪**（观察）：1.15 起 TUN stack 参数废弃（1.17 移除），我方服务端与客户端模板均不输出 stack，无影响；周度巡查内核 release notes 的破坏性变更/安全修复。2026-12-29 补：beta.5（12-23）新增 WireGuard peers 的 allowed_ips 废弃（1.17 移除，迁移指引见内核 migration 文档）；我方两脚本 WARP endpoint 仍输出 allowed_ips 全栈两条（sing-box.sh:4908、docker_init.sh:297 实查），1.14/1.15 仍有效、不影响现行生成；上游 v1.3.33 已提前删除该字段（理由 1.15 默认首个 peer），我方吸收时须先验 1.14.x 正式版无 allowed_ips 时 WARP 路由是否仍全通，不可盲删（见 U-08）。状态：观察中。
- **U-07 TrustTunnel 进展**（观察）：截至 2026-12-19，fscarmen 全家桶 5 个新提交与 sing-box 内核均未见 TrustTunnel 迹象；周度巡查留意内核/同行实证进展，有再评估。2026-12-29 复核：全家桶 HEAD 23979cb 全仓 grep 与内核 beta.5～beta.7 release notes 均无 TrustTunnel，无新实证。状态：观察中。
- **U-08 v1.3.33 argo 临时隧道域名 watcher**（3724235，12-23，功能）：意图——trycloudflare 临时隧道在 cloudflared 重启后域名变化、订阅里旧域名失效；逻辑——argo 守护内嵌 30 秒 watcher，以 cloudflared PID 变化判域名变化（纯本地 ps、零网络），变化时静默 sb -n 刷新订阅不 reload 内核，首轮比对 list 旧域名覆盖手动重启场景，切 token/Json 隧道自动清理 watcher 与 argo-watch.sh；同提交删除 WireGuard endpoint 模板 allowed_ips。我方现状：无 watcher（两脚本 grep watcher/argo-watch 零命中），临时隧道用户须手动刷新；allowed_ips 仍输出（见 U-06）。价值中高（临时隧道开箱可用性），风险：新增常驻 watcher 进程与自动执行 sb -n，吸收时须逐项对 AUDIT.md 复核（不引入遥测/远程脚本/无校验下载）、allowed_ips 删除须先验 1.14.x 兼容。许可证 GPL-3.0 同仓。建议：收（watcher 部分月度批；allowed_ips 删除待兼容实证后单独定）。工作量中。验收：临时隧道重启后 30 秒内订阅域名自动更新、切 token 后 watcher 清理干净、bash -n＋生成矩阵复测。状态：待评估施工（12-27 月度维护已登记于 MAINTENANCE.md）。
- **U-09 v1.3.34 mihomo Naive 输出＋h2-reality 传输修复＋Docker cert_200 续期守护**（f1f77a2，12-27，功能/修复）：意图——Clash/Mihomo 订阅此前不输出 Naive 节点（mihomo 已支持 type: naive），h2-reality 在 Clash 订阅写 network: http 与实际 h2 传输不符；逻辑——Clash 与 Clash2 订阅新增 Naive https/quic 双节点（protocol、udp-over-tcp、ca 复用 cert_200 单行证书、proxy-groups 引用对齐，Clash2 同步补入 h2-reality 与 Naive 并简化三数组按端口重排），h2-reality 改 network: h2，Docker Naive 新增 cert_200 到期前 24 小时续期守护（复用私钥、离线重建订阅、失败回滚、s6 cert-check 服务），另精简节点排序中间变量。我方现状实查：两脚本均无 CLASH_NAIVE/type: naive 输出（grep 0 命中），h2-reality 仍 network: http（sing-box.sh:6395、docker_init.sh:1155），Docker 无 cert 续期守护。价值高（AngelaMihomo/mihomo 客户端拿不到 Naive 节点、h2 节点传输字段错误属功能缺陷），风险：docker_init.sh 本提交 diff 约 2561 行（订阅生成抽函数重构），吸收须逐项对自家加固与双栈修补锚点复核、不可整段覆盖。许可证 GPL-3.0 同仓。建议：收；其中 h2 network: h2 为小步修复，建议提前排批，其余月度批。工作量中。验收：Clash/Clash2 订阅含 Naive 双节点且 mihomo 解析通过、h2 节点 network: h2、Docker cert 到期模拟续期与回滚、bash -n＋订阅生成矩阵复测。状态：待评估施工。
- **U-10 Naive 节点补 fingerprint/quic 字段**（23979cb，12-28，改进）：Naive http2/quic 节点均加 fingerprint（cert_200 SHA256 指纹），quic 节点加 quic: true 与 quic-congestion-control: bbr，上游称兼容 Concord 内核；同提交统一 Naive QUIC 命名、ShadowRocket/v2rayN 等地址变量 SERVER_IP_2 改 SERVER_IP_1。我方现状：无 Clash Naive 输出（同 U-09），本项依赖 U-09 先落地。价值中（证书指纹锁定与 QUIC 参数显式，合能力显式与数据安全），风险低（字段增补）。许可证 GPL-3.0 同仓。建议：收，与 U-09 同批。工作量小。验收：生成订阅字段齐全、mihomo 解析通过。状态：待评估施工。
- **U-11 内核 v1.14.12 与 1.15.0-beta.5～beta.7**（SagerNet/sing-box，12-23～12-28，观察）：正式版 v1.14.12（12-28）release notes 仅 Fixes and improvements，无安全修复/破坏性变更声明，我方安装/升级自动跟随、无配置适配动作；预发布 beta.6（12-24）同为 Fixes，beta.7（12-28）新增 NetBird endpoint/DNS server 与 ip_match_ptr DNS 规则项，beta.5（12-23）多 WireGuard peer/Tailscale 出口、MASQUE 按用户路由授权等，均为预发布不计正式水位。allowed_ips 废弃已并入 U-06。建议：观察，1.15 正式版发布时再评估 NetBird 等是否入候选。状态：观察中。

## 双栈审计与修复（2026-12-13 用户定版：代理类配置一律 IPv6/IPv4 双栈）

审计范围：两脚本全部配置模板与生成路径（含运行时下载的客户端订阅模板）。结论与处置：

- **服务端 DNS 策略**：原 ping 探测判定在单栈/探测失败时写 ipv4_only/ipv6_only（Docker 版探测失败默认 ipv4_only），已全部改 prefer_ipv4/prefer_ipv6；升级路径重读旧策略时同步归一化。服务端 DNS 服务器为 local 系统解析器（随主机双栈），未硬编码外部 DNS 以免改变信任面。
- **服务端入站**：协议入站全部 listen "::"（主脚本 13 处、Docker 10 处）；127.0.0.1 仅 shadowtls 后端与 Argo/nginx 反代后的 ws 入站（本地回环 by design）。nginx 订阅站 v4+v6 双 listen。WARP wireguard endpoint 地址 v4/32+v6/128、allowed_ips 0.0.0.0/0+::/0，本就双栈。NTP/http_clients 为域名/默认拨号，双栈。
- **客户端订阅模板（上游 fscarmen/client_template，无许可证，运行时下载）**：原为单栈——sing-box 模板 AAAA 查询直接 reject、fakeip 仅 inet4、TUN 仅 v4 地址、DNS 服务器全 v4；clash 模板 dns.ipv6=false、无 fake-ip-range6、nameserver 全 v4；clash2 无 ipv6 开关、nameserver 全 v4。处置：不 vendoring（无许可证），改为消费/落盘时幂等修补——sing-box 模板在生成订阅的 jq 管道中过滤（删 AAAA reject、fakeip 加 inet6_range fc00::/18、A+AAAA 走 fakeip、TUN 加 fdfe:dcba:9876::1/126、新增 google6 DoT v6 服务器并把 Global 模式 AAAA 路由到它、策略 *_only 归一化）；clash/clash2 模板落盘后 sed 修补（dns.ipv6=true、fake-ip-range6、nameserver/default/direct/proxy-server 各加 v6 条目；clash2 加 ipv6 开关与 v6 nameserver）。上游结构变化时 grep 守卫使修补自动跳过、不阻断生成，月度维护巡查模板结构。
- **顺带发现并修复（数据安全）**：主脚本 WARP 注册失败时回退写死的共享账户（私钥公开在仓），与 Docker 版早已移除的同类问题一致。已改为：注册失败跳过 warp-ep 与 OpenAI 解锁分流、删残留 endpoint 文件、双语警告含处理办法，其余协议照常。共享私钥/地址已从脚本清除（git 历史中的旧值视为已公开、不可再用）。
- **验证**：bash -n 双脚本通过；ShellCheck error 集合与修复前逐项相同；服务端基础配置三场景（WARP 成功/失败/无 TUN）生成后 sing-box 1.14.8 check 全过；客户端 sing-box 模板经修补+模拟替换后 check 通过且修补幂等；clash/clash2 修补两遍计数稳定、clash YAML 解析有效。
- **残留（如实）**：客户端 local 直连 DNS 仍为 AliDNS DoH IPv4（223.5.5.5，返回 AAAA 正常）；纯 IPv6 客户端网络下直连域名解析无 v6 通道，代理路径（fakeip6/google6 经节点 detour）不受影响。clash 模板无 TUN 节、clash2 无 fake-ip/TUN，属模板形态本身，未新增。

## 全撤：屏蔽功能移除（2026-12-09 用户令）

- 用户最终裁决：「还是不在服务端做这个，把屏蔽功能全撤了。」C-01（屏蔽大陆域名+IP）、C-02（屏蔽国内应用）及 DNS 接管已整体移除：两脚本的开关变量、判定与生成片段、已装菜单 9/10 项、`sb -G`/`sb -H` 与 `--BLOCK_CN`/`--BLOCK_CN_APP` 参数、语言条目 216–219、config.conf 两键、Docker 环境变量通道、README 功能行、CREDITS 中 mack-a 借鉴致谢，全部清零（两脚本 grep 残留引用为 0）。
- 验证：bash -n 通过；生成矩阵恢复原形态（route 仅 geosite-openai 集、规则 sniff/resolve/warp-ep，dns 无 rules 键，Docker 版同）；ShellCheck error 集合与移除前逐项相同（仍为 menu_setting 的 ACTION 定义解析误报组），无新增。
- 本节以下 C-01/C-02 与「DNS 接管+默认开启」各节仅作历史记录，功能已不存在。

## 纠正：默认开启撤销（2026-12-09 用户纠正）

- 用户看完验收口径后纠正：「这不是我要的结果，理想结果是不管国内国外都能正常使用，区别在于国内的不知道有 VPN」，并补充「或者都不知道有 VPN，但使用正常」。即总目标＝**两边都察觉不到 VPN、使用全正常**；屏蔽造成「国内连不上」与该目标相反。
- 据此撤销「默认开启」：新装默认关、Docker 未设环境变量即关；屏蔽（含 DNS 接管）保留为**防滥用自选**（防节点被拿去回访大陆服务引来风控/投诉），需要的人手动开（sb -G / sb -H）。已装机器沿用现有状态的口径不变。
- 目标映射（如实）：国内无感靠客户端分流（国内直连）＋应用侧查不到 VPN（AngelaClash CL-014 自研线）；国外无感取决于节点出口 IP 本身的信誉，非服务端脚本所能改变。本仓不承诺这两项，只保证默认不拦正常使用。

## 定版变更：DNS 接管 + 默认开启（2026-12-09 用户拍板，同日晚间已撤销，见上）

- 用户原意：直接在服务端做成透明代理的效果。据此两项定版：① **DNS 接管**——任一屏蔽开启时，route 在 sniff 后加 port 53 的 hijack-dns 规则，经节点的 DNS 查询劫持到本机 DNS 模块；05_dns 同步加 reject 规则（命中 geosite 并集即 REFUSED），解析阶段先拦一道。② **默认开启**——新装默认两项都开；已装机器不惊动：生成配置时沿用其现有 03_route 的开关状态，显式 false 永远优先；Docker 版环境变量未设即开、显式 false 才关。
- 内核实测（sing-box 1.14.8，受控本地环境）：经节点向 8.8.8.8:53 发 TCP DNS 查询，日志确认 hijack-dns 命中，baidu/bilibili 返回 REFUSED、境外域名正常解析；连接层三型拦截与境外放行回归全过。沙箱禁 UDP，UDP 查询路径未单独实测（TCP/UDP 共用同一 hijack 与 DNS 规则路径）。
- 开关（sb -G / sb -H）同步维护 route 的 hijack 规则与 05_dns 的 reject 规则，四步开关往返后两文件与原样逐字节等价（jq 语义比对）。

## C-02 屏蔽中国国内应用（2026-12-09 用户追加，与 C-01 同批实现）

- **口径**：服务端看不见「应用」本身，能落地的是屏蔽国内主流应用厂商与服务的域名集。2026-12-09 用户追加令「将中国国内主流常见应用一网打尽」，清单由 10 个扩至 **62 个**（含后续金融补充）官方 rule_set（SagerNet/sing-geosite，已对官方目录逐个核存在）：腾讯、阿里、百度、字节、抖音、B站、网易、小米、京东、美团、快手、拼多多、滴滴、知乎、爱奇艺、优酷、新浪（微博）、豆瓣、小红书、米哈游、华为、OPPO、VIVO、联想、携程、搜狗、斗鱼、虎牙、AcFun、喜马拉雅、银联、高德、饿了么、央视、工行、建行、平安、中国移动、中国联通、猿辅导、作业帮、学而思、钉钉、酷狗、酷我、搜狐、界面、36氪、简书、CSDN、博客园、开源中国、SegmentFault、掘金。无独立集的应用由母公司集覆盖（微信/QQ/腾讯视频→腾讯，支付宝/淘宝/天猫→阿里，今日头条/西瓜→字节，网易云音乐→网易）；中国电信、12306、招商银行等无官方独立集，靠 geosite-cn（C-01）兜底。
- **金融补充（2026-12-09 用户追加）**：再补银行金融集——category-bank-cn（国内银行汇总，无独立集的中小银行靠它覆盖）、category-securities-cn（证券汇总）、农行 abc、中行 boc、招行 cmb、中信 citic、东方财富 eastmoney、雪球 xueqiu；连同原有工行、建行、平安、银联。同批曾加的富途、老虎、币安、欧易、火币、库币 6 个集已按用户当日指令「国外的不要」移除——本开关只收国内应用，境外平台不入名单。总数 **62 个**。
- **代价提示**：开启 C-02 时启动需下载 62 个规则集文件（单个都很小），首次开启耗时与下载失败面大于 C-01；缓存建立后无感。
- **实现**：独立开关 BLOCK_CN_APP（`--BLOCK_CN_APP` / 配置文件 / 已装菜单第 10 项 / `sb -H` / Docker 环境变量），默认关；reject 规则与 C-01 并列（sniff 后、C-01 resolve 之前按域名直接判），与 C-01 可单独或同时开。切换与回滚机制同 C-01，开关往返后配置与原文件逐字节等价（jq 语义比对通过）。
- **状态**：已实现并推送（同 C-01 提交）；生成与切换离线验证全过，内核实测由 C-01 的 bilibili 样例覆盖（该域名同时命中 geosite-cn 与应用集）。
