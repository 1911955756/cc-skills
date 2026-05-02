---
name: sort-apply
description: 执行 sort_plan.csv：将文件复制到目标，将原始文件移动到 99_DELETE。参数：工作目录路径或名称
argument-hint: "<工作目录>"
allowed-tools: Bash
---

执行 `photokit sort apply`。

工作目录：如果 `$ARGUMENTS` 是绝对路径 → 直接使用。否则 `/data/work/$ARGUMENTS`。

步骤：
1. 确定工作目录并检查 `sort_plan.csv` 是否存在
2. 首先显示试运行（最多 20 行预览）：
   ```
   python3 -m photokit sort apply --workdir <workdir> --config /home/martin/PhotoKit/config.toml --dry-run
   ```
3. 显示试运行结果并询问用户是否要继续
4. 确认后执行实际应用：
   ```
   python3 -m photokit sort apply --workdir <workdir> --config /home/martin/PhotoKit/config.toml
   ```
5. 最终摘要：OK / 错误 / 原始文件在 99_DELETE 中