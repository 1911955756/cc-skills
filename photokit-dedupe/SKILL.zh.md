---
name: dedupe
description: 在收件箱和 MASTER 之间查找重复项（扫描 → 计划 → 应用）。参数：可选的工作目录名称
argument-hint: "[工作目录名称]"
allowed-tools: Bash
---

执行完整的 `photokit dedupe` 工作流程（扫描 → 计划 → 应用）。

工作目录：`/data/work/dedupe_$ARGUMENTS` 或 `/data/work/dedupe_$(date +%Y%m%d)`（如果没有参数）。

步骤：
1. 扫描（档案 + 收件箱一起）：
   ```
   python3 -m photokit dedupe scan \
     --dirs 10_MASTER 00_INBOX
   ```
2. 显示候选数量

3. 创建计划：
   ```
   python3 -m photokit dedupe plan --workdir <workdir>
   ```
4. 列出找到的重复项（数量、总大小）
5. 询问用户是否应执行应用

6. 确认后：
   ```
   python3 -m photokit dedupe apply \
     --workdir <workdir> \
     --quarantine /data/work/quarantine \
     --dry-run
   ```
   然后再次确认，然后不带 `--dry-run` 运行

7. 最终报告