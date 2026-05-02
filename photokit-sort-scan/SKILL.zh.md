---
name: sort-scan
description: 扫描收件箱目录并构建 inventory.csv。可选参数：工作目录名称（默认：sort_YYYYMMDD）
argument-hint: "[工作目录名称]"
allowed-tools: Bash
---

执行 `photokit sort scan`。

工作目录：如果指定了 `$ARGUMENTS`，使用 `/data/work/$ARGUMENTS`。否则生成 `/data/work/sort_$(date +%Y%m%d)`。

步骤：
1. 确定并显示工作目录
2. 执行命令：
   ```
   python3 -m photokit sort scan --config /home/martin/PhotoKit/config.toml --workdir <workdir>
   ```
   对于不同来源可选：
   ```
   python3 -m photokit sort scan --config /home/martin/PhotoKit/config.toml --workdir <workdir> --dirs <dir1> <dir2>
   ```
3. 总结结果（文件数量、inventory.csv 路径）
4. 提及下一步：使用相同工作目录的 `sort-plan`