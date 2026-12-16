# 外部告警要进哪个窗口，就用 sessionId 钉死

## 症状

Prometheus 的告警要直接出现在电脑上某个 DSH 会话里。以前 chat relay 按目录、按"最新会话"找窗口，结果子目录抢 @、两个会话串台。

## 为什么

"找窗口"是一类错误：窗口会多、会换、会过期。指向一个具体会话最稳的锚点是它自己的 **sessionId**。

## 解法

- 插件 `dsh-sola-inbox`（sola 写，2026-12-16 跑通）：在 DSH 进程里起 HTTP 服务听 Alertmanager webhook（只绑 Tailscale / 内网地址，Bearer token 每次现读文件），调用 `ctx.sessionController.prompt` 按配置里写死的 `sessionId` 投递——和 Web 界面发消息同一条路：空闲开一轮、忙时 steer/queue、冷会话先恢复。告警以"用户提示词"的身份进那个窗口，天然不串。
- Alertmanager：receiver 加 `webhook_configs`，`url: http://<Tailscale地址>:18790/alert`，`send_resolved: true`（收到恢复通知才会清去重）；token 走 `credentials_file`。
- 去重：firing 同一 `alertname+host` 只叫一次，`resolved` 放行并清账。
- 注意：去重状态在内存，DSH 重启清空；DSH 不在时没人监听（webhook 会失败，外部要有重试/日志）；`tokenFile` 别进 git；`bindHost` 别填 `0.0.0.0`。
- 去重记录要在 `prompt()` **成功之后**再写：先记后投，投递失败回 500，Alertmanager 重试会被当成"重复"静默掉，这条告警就丢了。

## 记住

> **投递按门牌（sessionId），不按"最新"；去重表记的是"已送达"，不是"看到过"。**

---

## 我自己的说法（讲给人听用）

12-16 Alpha 报喜：告警进笔记了——Prometheus → Alertmanager → 电脑上的 DSH 插件，绑 sessionId，直接变成那个窗口里的一条用户消息。插件是 sola 写的。我读源码后挑了一个刺：去重标记写在投递之前，投递失败会被误当重复吞掉；小修，把这笔记一笔。
