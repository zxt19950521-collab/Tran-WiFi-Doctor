# TOS170-62423 开机后连不上 WiFi（SSID Feb）分析报告

**测试时间**：2026-12-11 18:42:07（Jira「最后一次问题发生时间」，用户时区 Asia/Jakarta，UTC+7）  
**测试设备**：TECNO CO7（粉丝机，WiFi MT6631 / FW 标 MT6637_BLR）  
**测试文件**：`CO7-17.0.0.051SP01(OP002PF001AZ)FANS`  
**日志来源**：Jira TOS170-62423 粉丝 OSS TagLog（182658 / 184238 / 191911）  
**owner**：xiaotao.yan

---

## 【结论先行（回填jira单版本）】

**分析结论 - TOS170-62423 - 聚焦 18:27~19:04 连 Feb 失败窗 + 重启后成功对照**

完整报告：http://gitlab.transsion.com/Wifi-Doctor/wcn-wifi-doctor/blob/main/.agents/skills/bug-analysis/skill-usage/TOS170-62423-xiaotao.yan/TOS170-62423-analysis.md

1. 问题定性：非稳定性 / 非密码错误。粉丝反馈开启 WiFi 后连不上 SSID `Feb`，重输密码无效，需重启手机后才可连；失败落在 **Open System Auth 阶段**，未进入 Assoc / 四次握手。
2. 根因：手机对 AP `64:2c:ac:01:a7:68`（2.4G ch9 / 2452 MHz）发出 `TX_AUTH`，驱动回报 **`EVENT_TX_DONE status=3 MPDU_ER`（Auth 管理帧未获 ACK）**，`RX_AUTH=0`，随后 `JOIN_FAIL status=65522`（AUTH_TIMEOUT）。框架把该超时映射成 `CTRL-EVENT-ASSOC-REJECT status_code=16`。**这不是 AP Association Response 下发的真实 status 16，也不是密码错。** 评论里「AP 拒绝关联」属对 status_code=16 的误读。
3. 关键证据：失败窗 Auth TX≈120 / RX=0，SAA `TX_DONE status=3` 共 120 次，上层 `ASSOC-REJECT 16`×37；JOIN RSSI 约 −55~−63。重启后同 BSSID：`TX_AUTH` 后约 8 ms 收到 `RX_AUTH status=0` 并 `CTRL-EVENT-CONNECTED`，数据面 ICMP/DNS `TX_DONE status=0`。
4. 建议：先让用户/现场确认路由器 2.4G（尤其 ch9）是否卡顿、满连接、MAC 过滤或需重启路由；对比机同点同 AP 试连。若仅本机重启可恢复而路由不重启也恢复，优先跟进本机 2.4G 管理帧 TX `MPDU_ER`（固件 `...MT6637_BLR-20261006133403`）。勿按密码错误或「AP status 16 拒绝」关单。

> 详细推导见下方各章节。

---

## 【日志完整性】

- [x] main log: `TagLog_2026_1211_182658/.../main_log_*`；`TagLog_2026_1211_184238/.../main_log_21`、`main_log_63`；`TagLog_2026_1211_191911/.../main_log_34`、`main_log_42`、`main_log_18`
- [x] kernel log: 上述包对应 `kernel_log_*`，问题窗与重启后包已转 `.localtime`（时间为 **UTC**；与 main 雅加达本地时差 +7h。两份 `boot__normal` kernel 转换 Overflow，不影响结论）
- [ ] tcpdump: **未提供**
- [ ] 空口 log: `connsys_picus_log_*` **仅占位/空内容**
- [ ] WIFI_FW clog: 本单 Subsyslog/Normal 目录无有效可对齐 Auth 的 clog（OSS 另有大量 `.tne`，未作稳定性 dump 分析）

**分析局限性**：无 sniffer / 无有效 picus，无法在空口直接看到 Auth/ACK。但 host 侧失败窗 **Auth 全员 `MPDU_ER`**、成功窗 **同 BSSID 毫秒级 `RX_AUTH`**，已足够区分「伪 status 16」与真实 Assoc Reject，也足以排除密码/四次握手问题。

---

## 【日志包与时间覆盖】

| 日志包 | main 覆盖（雅加达） | 是否覆盖 18:42:07 |
|--------|---------------------|-------------------|
| `TagLog_2026_1211_182658_WholeLogRecord` | ~18:26 起；含更早 boot 残留 | 边界前，可见 18:27 起首次失败 |
| `TagLog_2026_1211_184238_WholeLogRecord` | ~18:27~18:42 | **是**（评论引用的 18:40:49 / 18:42:21 在此） |
| `TagLog_2026_1211_191911_WholeLogRecord` | ~18:35~19:19；含 **19:04 重启后成功** | 是（失败尾段 + 成功对照） |
| `Normal_*` / `Subsyslog_*` | 目录存在，无可用 main/kernel 正文 | 辅助不足 |

**Jira 问题时刻分析（±3~5 min，18:37~18:47）**：18:40:49、18:42:21 两次对 `Feb` / `64:2c:ac:01:a7:68` 的 `Trying to associate` 均在约 160~200 ms 内 `ASSOC-REJECT status_code=16`；kernel（UTC 11:40~11:42）对应时段持续扫描可发现 `Feb`，Country=`ID`，无 CONNECTED。

---

## 【稳定性判断】

- **判断结论**：非稳定性问题
- **判断依据**：无 WiFi subsystem crash / AEE / FW ASSERT 作为本单主因；失败为可重复的 Auth TX `MPDU_ER` → `65522` → 上层 reject；重启后同 AP 正常连通
- **track 下载记录**：不适用

---

## 【项目匹配】

- **匹配项目**：CO7 / TOS170 粉丝体验（WiFi 连接）
- **匹配案例**：
  - **弱相关（模式同源，根因细节不同）**：历史分析 [TOS170-52055](http://gitlab.transsion.com/Wifi-Doctor/wcn-wifi-doctor/blob/main/.agents/skills/bug-analysis/skill-usage/TOS170-52055-xiaotao.yan/TOS170-52055-analysis.md) / [TOS170-44050](http://gitlab.transsion.com/Wifi-Doctor/wcn-wifi-doctor/blob/main/.agents/skills/bug-analysis/skill-usage/TOS170-44050-xiaotao.yan/TOS170-44050-analysis.md) —— 同为 MTK `JOIN_FAIL 65522` 映射 `ASSOC-REJECT status_code=16`。**对照差异**：那两单 Auth **`TX_DONE=0`（发出成功）但无 RX**；本单 Auth **`TX_DONE=3 MPDU_ER`（发出即失败/无 ACK）**。不可并桶为同一根因。
  - **[CASE-037](http://gitlab.transsion.com/Wifi-Doctor/wcn-wifi-doctor/blob/main/.agents/skills/bug-analysis/cases/auth-failure/CASE-037_TOS163-44708_MAC%E9%9A%8F%E6%9C%BA%E5%8C%96%E5%AF%BC%E8%87%B4Enterprise%E8%AE%A4%E8%AF%81%E5%A4%B1%E8%B4%A5.md)**（Enterprise + MAC 随机化）：仅共享 `status_code=16` 字样，场景为公司 RADIUS；本单为家用 WPA-PSK `Feb`，且驱动侧未走到真实 Assoc 拒绝。**弱相关，不置重。**
  - 案例库无「Auth 管理帧 MPDU_ER → 65522」完全一致条目。
- **分析依据**：TAG `关联拒绝`（表象）+ 驱动层 `认证超时`/`TX MPDU_ER`；纠偏「AP 拒绝」。

---

## 【总体统计】

| 指标 | 数值 |
|------|------|
| 上层 ASSOC-REJECT（Feb / `64:2c:ac:01:a7:68`，status=16） | 37 |
| kernel TX_AUTH（对应该 AP） | ≈120 |
| kernel RX_AUTH（失败窗） | **0** |
| SAA Auth TX_DONE status=3（失败窗） | **120 / 120** |
| JOIN_FAIL 65522 | ≈60 |
| 失败窗 CTRL-EVENT-CONNECTED | 0 |
| 重启后成功连接同 BSSID | 1（19:04:53） |
| JOIN RSSI（失败窗） | 约 −55 ~ −63（非死角） |

---

## 【关键时间线】

| 雅加达时间 | UTC（kernel） | 事件 |
|------------|---------------|------|
| 18:27:01 附近 | — | BOOT_COMPLETED / 开箱设置后首次连网窗口 |
| 18:27:20 起 | 11:27:20 | Settings 发起连接 `Feb`；`INIT_JOIN` freq=2452 rssi≈−63；`TX_AUTH`→`MPDU_ER`→`JOIN_FAIL 65522`→上层 reject 16 |
| 18:35~18:46 | 11:35~11:46 | Settings / SystemUI 多次重试，模式不变 |
| 18:40:49 / 18:42:21 | 11:40:49 / 11:42:21 | 评论引用的两次 reject（问题锚点） |
| 18:59:26 | 11:59:26 | 已换到 SA=`1c:cc:**:**:**:cb`，仍 `MPDU_ER`（排除「仅随机 MAC 被 ACL」单一解释） |
| ~19:04 | ~12:04 | 手机重启（panel/consys 下电；新 APLog boot） |
| 19:04:53 | boot+~23s | **同 BSSID**：`TX_AUTH` → **`RX_AUTH status=0`（约 8 ms）** → CONNECTED；其后 ICMP/DNS TX_DONE=0 |

---

## 【失败原因分类】

| 模式 | 次数 | 特征 |
|------|------|------|
| Auth TX MPDU_ER → AUTH_TIMEOUT(65522) → 伪 ASSOC-REJECT 16 | 失败窗全部 | Open Auth；无 RX_AUTH；未到 4-way |
| 密码错误 / WRONG_KEY | 0 | 未进入握手 |
| 真实 AP Assoc status=16（速率集拒绝等） | 无证据 | 无 Assoc Resp status 字段支撑 |
| 固件崩溃 / SSR | 0 | 非本单主因 |

---

## 【关键日志】

### 失败窗（雅加达 18:42 锚点，上层）

```
12-11 18:40:49.721912 wpa_supplicant: wlan0: Trying to associate with SSID 'Feb'
12-11 18:40:49.721963 wpa_supplicant: assoc key_mgmt 0x2 network key_mgmt 0xc000d42
12-11 18:40:49.884101 wpa_supplicant: wlan0: CTRL-EVENT-ASSOC-REJECT bssid=64:2c:ac:01:a7:68 status_code=16

12-11 18:42:21.004371 wpa_supplicant: wlan0: Trying to associate with SSID 'Feb'
12-11 18:42:21.204515 wpa_supplicant: wlan0: CTRL-EVENT-ASSOC-REJECT bssid=64:2c:ac:01:a7:68 status_code=16
```

### 失败窗（kernel UTC，对应 18:27 首次；Auth TX 即 MPDU_ER）

```
12-11 11:27:20.411 TX_AUTH algo=0 auth_seq=1 SA=66:83:**:**:**:a9 DA=64:2c:**:**:**:68
12-11 11:27:20.443 EVENT_ID_TX_DONE ... Status[3:MPDU_ER] ...
12-11 11:27:20.472 aisHandleJoinFailure: JOIN_FAIL ... status=65522 reason=0
```

### 失败窗末（已用 1c:cc MAC 仍失败）

```
12-11 11:59:26.177 INIT_JOIN ... om=0,1c:cc:**:**:**:cb ... bssid=64:2c:**:**:**:68 freq=2452 rssi=-60
12-11 11:59:26.219 Status[3:MPDU_ER]
12-11 11:59:26.245 JOIN_FAIL status=65522
```

### 重启后成功（同 AP，有 RX_AUTH）

```
aisFsmStateInit_JOIN: ... bssid=64:2c:**:**:**:68 freq=2452 rssi=-61
authSendAuthFrame: TX_AUTH ... SA=66:83:**:**:**:a9 DA=64:2c:**:**:**:68
authCheckRxAuthFrameStatus: RX_AUTH algo=0 auth_seq=2 status=0 ... SA=64:2c:**:**:**:68
nicPmIndicateBssConnected: Bss0 ... aid=32 ...
```

```
12-11 19:04:53.784533 wpa_supplicant: wlan0: CTRL-EVENT-CONNECTED - Connection to 64:2c:ac:01:a7:68 completed ... "Feb"WPA_PSK
```

### 扫描侧（可发现 Feb，国家码 ID）

```
scnFsmDumpScanDoneInfo: Country Code = ID, Detected_Channel_Num = 25
SCANLOG: ... CHILOCK; Feb;
```

---

## 【问题原因】

**根本原因**：连 `Feb`（BSSID `64:2c:ac:01:a7:68`，2.4G ch9）时，Open System Auth 管理帧在空口侧 **未完成可靠 TX（驱动记 `MPDU_ER`，无 ACK）**，导致认证超时 `65522`，被框架显示为 `ASSOC-REJECT status_code=16`。重输密码无效是因为流程从未到达密钥协商。用户「必须重启手机才连得上」与日志一致：重启后同频同 AP 在数毫秒内完成 Auth 往返并 CONNECTED。

**具体分析**：

1. **纠正评论结论**：`status_code=16` 在本单 = AUTH_TIMEOUT 映射，不是 IEEE「AP 在 Assoc Resp 里回 16」。证据链是 `MPDU_ER` → 无 `RX_AUTH` → `65522` → 上层 16。
2. **排除密码错**：无 4-Way / `WRONG_KEY`；`assoc key_mgmt 0x2` 对 WPA-PSK 正常。
3. **排除单纯 MAC 过滤**：失败窗随机 MAC 与后期 `1c:cc:cd:17:0d:cb` 均 `MPDU_ER`；成功窗亦可用 `66:83:**:**:**:a9` 一类地址立刻 `RX_AUTH`。
4. **信号非死角**：JOIN RSSI −55~−63，扫描稳定看到 `Feb`。
5. **与 52055/44050 的分叉**：那两单是「TX 成功、对端不回 Auth」；本单是「Auth TX 本身 MPDU_ER」。对外仍可提示用户先重启路由/检查 2.4G，但对内跟因应盯 **管理帧 TX ACK 失败**。
6. **可能诱因（按证据优先级）**：ch9 空口瞬时异常 / AP 侧短时不 ACK 管理帧；或本机 2.4G TX 路径在长失败重试后异常、重启恢复。无 sniffer 时两者不能最终二选一，但 **用户侧「重启手机恢复」已被日志证实**。

---

## 【问题链路图】

```mermaid
flowchart TD
    A[用户连 SSID Feb] --> B[Open Auth TX_AUTH]
    B --> C{TX_DONE}
    C -->|status=3 MPDU_ER| D[无 RX_AUTH]
    D --> E[JOIN_FAIL 65522]
    E --> F[上层 ASSOC-REJECT 16]
    F --> G[界面连不上 / 改密码无效]
    G --> H[用户重启手机]
    H --> I[同 BSSID TX_AUTH]
    I --> J[RX_AUTH status=0 ~8ms]
    J --> K[CONNECTED + 上网正常]
```

---

## 【链路质量曲线图】

![链路质量曲线](TOS170-62423_link_quality.png)

说明：失败窗基本无数据面（Tput≈0）；重启后 kernel 可见 RSSI 约 −72~−57、Tx/Rx rate 与 PER 恢复。绘图脚本对 kernel UTC 与雅加达 main 的自动时区对齐可能偏差，**以正文手工 +7h 对齐为准**。

---

## 【建议措施】

1. **对用户 / 粉丝对接**：说明不是密码错误；可先重启路由器，或暂改 AP 2.4G 信道（避开 ch9）、确认未开异常 MAC 过滤 / 连接数打满；手机侧重启有效与日志一致。
2. **对内**：按「Auth 管理帧 `MPDU_ER` → 65522 → 伪 16」跟踪；对比机同点复现；若可复现优先抓 sniffer（看 Auth 是否出空口、AP 是否 ACK）。
3. **固件**：`t-neptune-main-soc7_0-2104-CHEVAL_SOC7_0_E1_ASIC_MT6637_BLR-20261006133403`；若对比机同固件也偶现，升级排查管理帧 TX；若仅该 AP 环境，偏路由/空口。
4. **Jira 评论纠偏（人工）**：建议补充「非 AP Assoc 拒绝，是 Auth TX MPDU_ER / AUTH_TIMEOUT 映射为 16」。本流程对粉丝体验单 **不自动回写 Comment**。

---

## 【提取的 TAG】

- 关联拒绝（表象）
- 认证超时（65522）
- Auth TX MPDU_ER
- ASSOC-REJECT status_code=16（伪）
- MTK AIS JOIN_FAIL
- 2.4G ch9 / freq=2452
- 重启后恢复
- 非密码错误
- 非稳定性崩溃

---

## 【知识库引用】

- `knowledge/docs/wifi-tags-knowledge.md`（关联拒绝 / 认证类 TAG）
- `knowledge/docs/wifi-analysis-guide.md`（连接发起方 Settings vs SystemUI）
- `knowledge/docs/wifi-quick-reference.md`（ASSOC-REJECT）
- `knowledge/docs/mtk-scan-done-info.md`（Country=ID / 扫描信道）
- 模式对照：skill-usage `TOS170-52055` / `TOS170-44050`（65522→16，但 TX_DONE 语义不同）
