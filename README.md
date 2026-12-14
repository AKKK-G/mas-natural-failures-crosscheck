# MAS 自然失败轨迹交叉核验

本仓库供获授权的研究核验者使用。数据包含 167 条三角色多智能体系统自然失败轨迹，其中 DA-Code 129 条、Spider 2.0 38 条。

## 下载与核验

1. 打开仓库的 [Releases](https://github.com/AKKK-G/mas-natural-failures-crosscheck/releases/tag/v1.0.0)，在 v1.0.0 的 Assets 中下载 `natural-failures-167-crosscheck.zip` 和同名的 `.sha256` 校验文件。请使用核验包，GitHub 自动生成的 Source code 只包含仓库文件。
2. 完整解压核验包，阅读包内 `README.md`。从 `index.csv` 中找到每条轨迹，结合 `MAS/` 的角色职责、工具定义和 `full/` 的初始审计视图进行独立核验。
3. 在 `runs/<trace_id>/audit/` 下查阅原始交互、工具记录、工作区数据版本、构建脚本、日志和交付物。仅按证据阅读脚本和日志，请勿执行。
4. 每位核验者单独填写并回传 `review.csv`，保留原轨迹编号。证据不足时可以填写 uncertain。

请将原始数据和执行记录限于约定的研究核验范围内使用。

## 完整性

压缩包共 1,639,558,491 字节，SHA-256 校验值为 `5f05b6c2e3ded1115e8c1d34d1eeb0e923921bd502bdbe2dd8ed8cb78ed29d90`。
