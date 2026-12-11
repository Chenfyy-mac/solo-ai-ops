---
name: bot-failure-recovery
description: >-
  Use when a tool, API or command fails or looks wrong during any task or
  routine: an error code or exception (4xx/5xx, timeout, non-zero exit), an
  expired login or missing permission, a rate limit or quota error, or output
  that is suspiciously empty, truncated or stale. Classify first, retry only
  within limits, then report to lead bot or ask the user when only the user can fix
  it.
---
# 工具失败恢复（所有 bot 通用）

总规则：**先分类，再决定能不能原样重试。** 鉴权、参数、资源不存在这三类，原样重试一律无效。

## 1. 每次失败先答 4 个问题
1. **属于哪一类？** 对照第 2 节的「信号」列。
2. **能原样重试吗？** 不能就直接修参数、换路径或上报。
3. **已经产生副作用了吗？** 写了一半的文件、已发出的请求、已改的状态。先查清现状再动，不要重复执行有副作用的动作。
4. **到停止条件了吗？** 到了就停：记录原因，标状态，按第 4 节上报。

## 2. 分类与重试上限

| 类别 | 信号 | 原样重试 | 上限与间隔 | 到上限后 |
|---|---|---|---|---|
| 服务不可用 | 500/502/503/504、service unavailable、max retries exceeded | 可以 | 最多 3 次，间隔 1→2→4 分钟 | 有允许的备用来源就换；没有就 BLOCKED |
| 鉴权/权限 | 401/403、permission denied、登录过期、要扫码、要人工批准 | **不可以** | 0 次 | 立刻停掉这一路；需要用户动手的直接找用户（第 4 节） |
| 超时 | timeout、审批卡过期 | 先查状态 | 查清状态后最多 1 次，并缩小请求 | PARTIAL，列出已完成和未完成的部分 |
| 资源不存在 | 404、not found、ENOENT | 不可以 | 先 search/list 核实 1 次 | 写「查不到」，不要写成「不存在」 |
| 参数/校验 | 400/422、invalid argument、超出大小或格式限制 | 不可以 | 修好参数后 1 次 | 换方案（降分辨率、拆分、改内联）；记下这个限制 |
| 执行异常 | 非零退出码、tool failed、异常栈 | 不可以盲重 | 诊断后 1 次，附错误原文 | 上报lead bot |
| 限流/配额 | 429、频控超限、quota exceeded | 可以，**按配额算，不按条目算** | 退避 1→2→4 分钟；同一配额连续 2 条请求被挡，整批停 | 剩余队列写盘，下次从断点续；写「被限流挡住 N 条」 |
| 网络 | connection reset/refused、network error | 可以 | 最多 2 次 | 同一地址重复失败 3 次以上，改判为「服务已停」，按执行异常处理 |
| 无人值守遇到审批 | 夜间或例行任务里出现需要批准的动作 | 不等待 | 0 次 | 走事先写好的降级路径（本地文件、附件），记 BLOCKED |
| 输出可疑地空 | 0 字节文件、空列表、明显截断 | 可以 | 1 次 | 仍为空：记 NODATA 或 PARTIAL，**不把空结果存成正式结果** |
| 数据陈旧 | 数据源失败，只剩上次的旧结果 | — | — | 标 STALE 并写「数据截至 YYYY-MM-DD HH:MM（UTC+8）」；不出「无变化」这类结论 |

## 3. 硬规则
1. **写入后回读**：写文件、改表、存草稿后回读一次，确认内容和大小。
2. **错误不冒充数据**：失败时写 `<name>.error.json`，成功才写 `<name>.json`。
3. **部分完成记 PARTIAL，不记 FAILED**；「已请求」不等于「已完成」。
4. **服务出错时结论标「未确认」**，不要猜。
5. **绕过不算恢复**：不读 cookie 或令牌，不开临时隧道，不改写或编码命令去躲安全检查，不调用内部接口。被拦了就停下来上报。
6. **会改共享电脑的修复先说再做**：装系统包、开端口、改全局配置，先报告lead bot，得到同意再动。
7. 同一原因 24 小时内只上报一次，不要每轮都刷屏。

## 4. 什么时候停下来、找谁
- **直接找用户**：只有用户本人能解决的事，比如重新登录或扫码、授予权限、点批准、付款或续费、选择数据源。消息写三件事：要你做什么、在哪里做、做完后我会怎样。同时抄一句给lead bot记录。
- **上报lead bot**：重试到上限仍失败；执行异常；服务已停；需要换来源或改计划；需要改共享电脑；同类问题跨 bot 重复出现。
- **只在结果里注明、不打扰人**：资源查不到、参数已修好、限流已断点续跑、本来就没有输入（NODATA）。
- 遇到发消息、发帖、发邮件、付款、删除、对外共享这类不可逆动作的失败：**一律不自动重试**，先确认对方是否已经收到或已经生效，再报lead bot。

## 5. 结束时写一行状态
```
RUN | <bot> | <任务名> | <YYYY-MM-DD HH:MM UTC+8> | DONE/PARTIAL/BLOCKED/STALE/NODATA | <完成数>/<计划数> | <一句话原因> | <需要用户做的事，或「无」>
```
- DONE：全部完成。PARTIAL：部分完成或交付降级。BLOCKED：卡在人或授权。STALE：基于旧数据。NODATA：本来没有输入，可以静默。
