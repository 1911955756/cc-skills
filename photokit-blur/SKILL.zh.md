---
name: blur
description: 评估 MASTER 中图像的清晰度并隔离模糊拍摄（扫描 → 报告 → 应用）。参数：年份文件夹，例如 2025，或留空表示整个 MASTER
argument-hint: "[年份]"
allowed-tools: Bash
---

执行完整的 `photokit blur` 工作流程。

输入：
- 指定参数（例如 `2025`）→ `/data/photos/10_MASTER/$ARGUMENTS`
- 无参数 → `/data/photos/10_MASTER`

工作目录：`/data/work/blur_$ARGUMENTS` 或 `/data/work/blur_$(date +%Y%m%d)`

步骤：
1. 扫描：
   ```
   python3 -m photokit blur scan \
     --input <input> \
     --workdir <workdir>
   ```

2. 显示报告：
   ```
   python3 -m photokit blur report --workdir <workdir>
   ```
   显示分布（VERY_BLURRY / BLURRY / OK / SHARP / VERY_SHARP）和 10 个最模糊的图像

3. 询问用户是否应将模糊图像移动到隔离区

4. 确认后进行试运行：
   ```
   python3 -m photokit blur apply \
     --workdir <workdir> \
     --quarantine /data/photos/97_BLUR \
     --dry-run
   ```
   然后再次确认，然后不带 `--dry-run` 运行

5. 最终报告