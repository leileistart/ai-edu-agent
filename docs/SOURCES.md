# 源项目核实数据快照

> 采集时间：**2026-12-31**（GitHub API 实时值，认证配额）
> 说明：原图星标为 2026-12-02 口径；表内为核实当天实况。维护状态以近 90 天提交与最后推送日期判断。

| # | 仓库 | Star | Fork | Open Issues | 主语言 | 许可 | 最后推送 | 创建日期 | 维护判断 |
|---|---|---:|---:|---:|---|---|---|---|---|
| 01 | `HKUDS/DeepTutor` | 70,116 | 8,513 | 722 | Python | Apache-2.0 | 2026-12-31 | 2025-12-28 | 极高活跃 |
| 02 | `THU-MAIC/OpenMAIC` | 49,811 | 7,635 | 68 | TypeScript | MIT | 2026-12-31 | 2026-03-11 | 极高活跃 |
| 03 | `lfnovo/open-notebook` | 43,461 | 5,033 | 144 | TypeScript | MIT | 2026-12-29 | 2024-10-21 | 高活跃 |
| 04 | `virgiliojr94/book-to-skill` | 41,393 | 4,452 | 36 | Python | MIT | 2026-12-28 | 2026-05-01 | 高活跃 |
| 05 | `stanford-oval/storm` | 32,110 | 3,036 | 137 | Python | MIT | 2025-09-30 | 2024-03-24 | **停更** |
| 06 | `MODSetter/SurfSense` | 17,715 | 1,770 | 70 | Python | Apache-2.0 | 2026-12-30 | 2024-07-30 | 中高活跃 |
| 07 | `janestreet/agent_skills` | 22,859 | 1,626 | 7 | — | MIT | 2026-11-30 | 2026-11-03 | 冻结参考件 |
| 08 | `mengxi-ream/read-frog` | 10,826 | 858 | 52 | TypeScript | **GPL-3.0** | 2026-12-31 | 2025-04-16 | 极高活跃 |
| 09 | `lamm-mit/PDF2Audio` | 1,385 | 179 | 12 | Jupyter Notebook | Apache-2.0 | 2025-04-18 | 2024-09-22 | **基本停更** |
| 10 | `thiswillbeyourgithub/AnkiAIUtils` | 901 | 35 | 5 | Python | **AGPL-3.0** | 2026-06-01 | 2024-03-29 | 低活跃 |

## 关键校正

1. **Socratic Tutor 不是独立仓库**：它是 `janestreet/agent_skills` 中唯一的 `socratic-tutor/SKILL.md`（102 行教学规范），原图带 `*` 的 14.0k 为所在仓库星标，现为 22,859。
2. **许可红线**：Read Frog 为 GPL-3.0（可购商业授权），AnkiAIUtils 为 AGPL-3.0；闭源商业化需自研等价机制。其余为 MIT / Apache-2.0。
3. **只借机制、不引依赖**：STORM、PDF2Audio、AnkiAIUtils 维护已停滞或低频，避免进入生产依赖链。

## 补充样本（2026-12-31 新增，非原图 10 项）

| 仓库 | Star | Fork | Open Issues | 主语言 | 许可 | 最后推送 | 创建日期 | 维护判断 |
|---|---:|---:|---:|---|---|---|---|---|
| [`Liangjiu224/ShuQian-Study`](https://github.com/Liangjiu224/ShuQian-Study) | 13 | 1 | 1 | TypeScript | MIT | 2026-12-25 | 2026-12-13 | 单人活跃、12 天 6 版；累计下载 271 次（v3.3.5：Win 14 + APK 31）；**参考实现，不作依赖** |

> 详见 [`补充研究-ShuQian-Study个案.md`](补充研究-ShuQian-Study个案.md)。

## 一手资料入口

- 完整 8 维度分析见根目录 [`AI学习智能体-开源项目深度研究报告.html`](../AI学习智能体-开源项目深度研究报告.html)
- 各项目 README 与 `socratic-tutor/SKILL.md` 原文于 2026-12-31 逐份核对，关键源码（DeepTutor 架构文档、PDF2Audio `app.py`、Read Frog `package.json`、DeepTutor `pyproject.toml`）同步核查。
