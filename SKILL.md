---
name: welike-daily-diff
description: Daily comparison of WELIKE task bitable — takes a snapshot, compares with previous day, and outputs a structured diff report (new tasks, completions, status changes, assignee progress). Cron-driven at 21:00 daily.
version: 1.0.0
author: auto-generated
metadata:
  hermes:
    tags: [welike, diff, daily, comparison, feishu, bitable, task]
    prerequisites: [lark-cli with user OAuth, Python 3]
---

# WELIKE Daily Diff — WELIKE 工作表格日常对比

## 触发条件

- 「对比今天和昨天的WELIKE工作」
- 「WELIKE 日变化」
- 「看看今天表格有什么变化」
- 「日常对比」

## 工作流

### 数据源

WELIKE 待办多维表格，配置见 `skill:group-task-auditor`。

| 项目 | 值 |
|:-----|:----|
| base_token | `IdsobZYoxayHRbsphqIcnXIHnhg` |
| table_id | `tblxJOksjlcarxDX` |
| 读取命令 | `lark-cli base +record-list --base-token ... --table-id ... --limit 200` |

### 核心脚本

```bash
~/.hermes/scripts/welike-daily-diff.py
```

**功能：**
1. 拉取 WELIKE 待办表格最新数据（全量）
2. 解析每条记录的状态、负责人、项目归属
3. 与上一个工作日的快照对比
4. 输出结构化差异报告，包含：
   - 总体增减（任务总数变化）
   - 各负责人完成率变化
   - ✅ 新完成的任务
   - ▶️ 新开始的任务
   - 🆕 新增任务
   - 🗑️ 移除任务
   - ⚠️ 待处理任务汇总
5. 保存今日快照到 `~/.hermes/welike-snapshots/`

**用法：**

```bash
# 日常对比（自动取最近两个快照）
python3 ~/.hermes/scripts/welike-daily-diff.py

# 强制重新取数（覆盖今日快照）
python3 ~/.hermes/scripts/welike-daily-diff.py --force
```

### Cron 自动运行

每天 21:00 自动执行并推送差异报告到用户飞书：

| 配置 | 值 |
|:-----|:----|
| Job ID | `119913c03918` |
| 时间 | `0 21 * * *`（每晚 21:00） |
| 频率 | 每日 |
| 交付 | 自动推送到飞书 |

### 快照存储

```
~/.hermes/welike-snapshots/
├── 2026-05-25.txt     ← 原始 lark-cli 输出
├── 2026-05-25.json    ← 结构化快照
├── diff_2026-05-25_to_2026-05-26.md  ← 每日差异报告
└── ...
```

### 辅助快速对比（手动）

当需要立即对比时：

```bash
# 1. 手动取快照并对比
cd ~ && python3 ~/.hermes/scripts/welike-daily-diff.py --force

# 2. 查看最新差异报告
ls -t ~/.hermes/welike-snapshots/diff_*.md | head -1 | xargs cat
```

## 差异检测逻辑

| 变化类型 | 判定规则 |
|:---------|:---------|
| ✅ 完成 | 昨日状态含"进行中"或"未开始"，今日全部状态含"完成" |
| ▶️ 开始进行 | 昨日状态含"未开始"，今日含"进行中"且未全部完成 |
| 🆕 新增任务 | 今日有而昨日无（按 Objective 字段匹配） |
| 🗑️ 移除任务 | 昨日有而今日无（按 Objective 字段匹配） |
| 👤 完成率变化 | 各负责人 done/total 变化百分比 |

## 团队成员

| 姓名 | 类型 | open_id |
|:-----|:----:|:--------|
| 孙德家 | 全职 | `ou_c54defbe29409d4eae16e81b942bd3f2` |
| 俎昕元 | 兼职 | `ou_ccaa37bab92b08a38d3240f24c8821e9` |
| 沈子涵 | 兼职 | `ou_cd18c12ac9c842bb529ab3d6bd8e3103` |

## 注意事项

- 快照按日期命名，跨年没问题
- 脚本使用 nvm 22 + npx 调用 lark-cli，需确保安装
- 首次运行会提示"没有历史快照"，从第二次开始自动对比
- 如果 lark-cli 认证过期，需重新 `lark-cli auth login`
- **用户确认「已授权」后**：即使 `lark-cli auth status` 仍显示 user missing（keychain 写入滞后），**直接重跑** `python3 ~/.hermes/scripts/welike-daily-diff.py --force`；以脚本能否拉到 bitable 为准，不单信 status 输出
- 如果 lark-cli 返回空记录，可能是 `--format json` 导致的问题，去掉它再用默认表格格式
- 如果脚本 fork 子进程时出错，检查 nvm 路径：`~/.nvm/nvm.sh` 必须存在

### ⚠️ npx 管道坑

**不要 pipe `npx @larksuite/cli` 输出到另一个脚本。** 因为 npx 的 nvm 日志会污染 stdout 导致 JSON 解析失败：

```bash
# ❌ 错误的做法 — 管道另一端会收到 "Now using node v22..." 等日志
npx @larksuite/cli base +record-list ... | python3 parse.py

# ✅ 正确的做法 — 先写文件再读取
npx @larksuite/cli base +record-list ... > /tmp/dump.txt 2>&1
python3 parse.py < /tmp/dump.txt
```

同样，`npx @larksuite/cli (...) > /tmp/file.json` 时用 `2>&1` 重定向 stderr，否则 nvm 的 "Now using node" 日志会跑到终端外不进入文件。实际 JSON 数据是以 `{` 开头的那一行。
