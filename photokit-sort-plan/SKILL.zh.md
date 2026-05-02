---
name: sort-plan
description: 从 inventory.csv 生成 sort_plan.csv，包含设备路由（MASTER / MANUAL_SORT / SCREENSHOTS）。参数：工作目录路径或名称
argument-hint: "<工作目录>"
allowed-tools: Bash
---

执行 `photokit sort plan`。

工作目录：如果 `$ARGUMENTS` 是绝对路径 → 直接使用。否则 `/data/work/$ARGUMENTS`。

步骤：
1. 确定工作目录并检查 `inventory.csv` 是否存在
2. 执行命令：
   ```
   python3 -m photokit sort plan --workdir <workdir> --config /home/martin/PhotoKit/config.toml
   ```
3. 从输出中显示路由概览（多少 → MASTER、MANUAL_SORT、SCREENSHOTS）
4. 指出：`sort_plan.csv` 可以在应用前手动编辑（例如更改机密照片的 dst_root）
5. 提及下一步：使用相同工作目录的 `sort-apply`