---
name: classify
description: 基于 CLIP 的图像分类（人物/风景/动物/文档/...）。已分类的图像将被跳过。参数：目录
argument-hint: "<目录>"
allowed-tools: Bash
---

执行 `photokit classify scan`。

输入目录：如果 `$ARGUMENTS` 是绝对路径 → 直接使用。否则 `/data/photos/$ARGUMENTS`。

步骤：
1. 确定目录并显示图像数量
2. 开始扫描（已分类的将被跳过）：
   ```
   python3 -m photokit classify scan \
     --input <目录> \
     --config /home/martin/PhotoKit/config.toml
   ```
   注意：首次运行将加载 CLIP 模型（~500 MB）。之后它将保留在 RAM 中。
3. 扫描后自动显示报告：
   ```
   python3 -m photokit classify report \
     --config /home/martin/PhotoKit/config.toml
   ```
4. 总结结果：每个类别有多少图像，提示 XMP:Subject 标签

注意：使用 `--force` 将重新处理已分类的图像。