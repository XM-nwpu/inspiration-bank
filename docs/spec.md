# 规范：嵌入式示例模块

> 本文件用于满足 G1 规范门禁。真实项目中这里应写完整的需求与验收标准。

## 目标

在 `inspiration-bank` 仓库验证「规范驱动开发 + 机器可执行门禁」的最小闭环。

## 范围

- 提交一份工作流定义（`.github/workflows/embedded-product.yml`）
- 提交一份状态机定义（`workflow-states.yaml`）
- 提交各门禁所需的证据文件

## 完成标准

1. Actions 中 `Embedded Product Pipeline` 的 6 个 job 全部通过。
2. `Pipeline Complete` 显示成功，绿色对勾。
3. 任一门禁失败时，后续 job 被跳过，汇总 job 判失败。
4. 状态机定义的 6 个状态与 5 条合法跳转可被机器读取。

## 非目标

- 不接入真实硬件与烧录流程（示例阶段用占位测试证据代替）。
- 不配置外部设备与真实编译工具链。
