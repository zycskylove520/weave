# 第 6 岗 · 评审（评审自审）

> 按岗投影，不新增规范：进入条件与准出以 `SKILL.md` §2.1 为准，执行细则以所列路径为准。本文件是 `SKILL.md` §2.1 第 6 行的展开，供前台自查与分支 2 派活引用。

- **承接方式**：分支 1 =主控兼演（无子代理时用新上下文或逐条自审代替）；分支 2 =主控派来的独立执行者（前台不直接派活给本岗）。
- **进入条件**：测试全绿、证据齐全；**没通过检查的改动不送审**；必须看最终 diff + 真实测试输出，不在半成品上评审。
- **本岗交接物**：`.project_memory/tmp/BRIEF.md`（仓库 / 基线 / diff 命令 / 目标一句 / 范围外 / 检查结果）+ `.project_memory/tmp/FINDINGS.md`（findings 表：`id / 严重度 / 文件:行 / 问题 / 修法 / 状态`），首行给 `VERDICT: APPROVE | CHANGES`。
- **准出与拍板**：`VERDICT: APPROVE` 且 **4 轮封顶** → 可交付；APPROVE 附带的 should/nit 逐条标明修/已知限制；争议两次由 **主控** 定夺。
- **本岗专属禁止动作**（P0 与 `SKILL.md` §4.1 已列的不再重复）：评审者只看不改、不提交、不推送；风格问题除非掩盖 bug 否则忽略；以"评审已过"为由跳过 should 收尾改动的验证；diff 变大不削回。

## 职责要点

- **圈范围**：`git status --short` 圈范围，不 stash/discard/带入无关文件；`git merge-base` 定基线，同一 diff 命令看到底。
- **严重度分级**：`blocker`（目标用例就是错的）/ `should`（真 bug，但不破坏目标用例）/ `nit`（风格/文档/死资源）；读 diff 周围代码，找 bug、坏掉的调用方、与目标不符的缺口，标记目标不需要的代码。
- **逐条自判**：同意 → 做最小修复（优先删/收窄）；不同意 → 带 `文件:行 + 输出` 反驳；nit/范围外 → 一句拒绝；只剩 nit 或 APPROVE 就停。
- **should/nit 收口**（`core/review.md` §4.5/§4.6）：可安全收尾的小 should 由分支 1 同一 agent / 分支 2 承接 agent 在 APPROVE 后局部修复、**重跑窄检+全套并补记 FINDINGS**（含真实输出与日期）；涉及大改或需上游重审 → 退回对应岗位，不交给主控或前台执行；nit 修或明确写进交付说明的"已知限制"，不许沉默。

## 该读规范（路径指针）

`core/review.md` §1–§4.6 · `core/verification.md` · `SKILL.md` §2.1 / §4.1 / §七 · `workflows/feature.md` 第 13 步 · `workflows/multi-agent-feature.md` §6。

## 派活要点（分支 2）

派活单须带：最终 diff 命令与基线、PRD 目标与范围外说明、测试/VERIFY-LOG 路径、BRIEF/FINDINGS 落盘位置。分支 2 下主控与前台均不亲自改代码；收尾修复须派回研发或独立核验 agent 重跑验证并补记 FINDINGS，状态可见后才转第 7 岗；工程记忆目录由主控唯一写，本岗不写规范层。
