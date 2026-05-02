---
name: rollover
description: 重命名 Fujifilm X-T30（和其他相机）具有溢出计数器的文件。参数：输入目录（相对于 /data/photos/00_INBOX/ 或绝对路径）
argument-hint: "[输入目录]"
allowed-tools: Bash
---

执行 `photokit rollover rename`。

输入目录：
- 无参数 → `/data/photos/00_INBOX/FUJIFILM X-T30`
- 相对路径 → `/data/photos/00_INBOX/$ARGUMENTS`
- 绝对路径 → 直接使用

步骤：
1. 确定输入目录并计数文件
2. 试运行（显示最多 20 个重命名以供预览）：
   ```
   python3 -m photokit rollover rename --input "<input>" --config /home/martin/PhotoKit/config.toml --dry-run --verbose
   ```
3. 显示结果并获取确认
4. 确认后实际重命名：
   ```
   python3 -m photokit rollover rename --input "<input>" --config /home/martin/PhotoKit/config.toml
   ```
5. 摘要：已重命名 / 已跳过 / 错误