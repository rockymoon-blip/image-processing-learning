# 图像处理学习路径

本地学习图像处理技术的项目，目标是掌握从传统图像处理到 YOLO 深度学习检测，再到嵌入式部署的完整链路。

## 学习者背景

- Python 基础水平，边学边巩固
- 数学（线代/微积分）学过但需要复习
- 最终目标：红外图像处理、无人机识别、小目标检测 → 嵌入式移植

## 学习原则

- 每个知识点：理论笔记 → 代码示例 → 练习题
- 高频小任务驱动，学完即练
- 每阶段末有综合实战项目
- 大功能完成后 commit，message 使用中文

## 项目结构

```
stage1_foundations/    基础夯实（Python/数学/图像基础）
stage2_core_ir/        核心处理 + 红外图像入门
stage3_features/       特征提取与检测进阶
stage4_yolo/           YOLO + 深度学习检测
stage5_embedded/       嵌入式移植 + 综合实战
resources/             共用资源（数据集、工具脚本等）
```

每个阶段内：
- `notes/`     理论笔记
- `exercises/` 练习题
- `projects/`  实战项目（stage1 为 `project/`）

## Commit 规范

- `feat: xxx` — 新功能/新内容
- `fix: xxx` — 修正错误
- `refactor: xxx` — 重构
- 完成大功能模块并调试通过后再 commit
