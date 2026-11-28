# 任务拆解：嵌入式示例模块

> 本文件用于满足 G2 拆解门禁。

## 阶段

| 阶段 | 任务 | 产物 | 门禁 |
|---|---|---|---|
| 1 | 定义规范 | `docs/spec.md` | G1 |
| 2 | 拆解任务 | `docs/plan.md`、`PROGRESS.md` | G2 |
| 3 | 编写工作流 | `.github/workflows/embedded-product.yml` | G3 |
| 4 | 生成测试证据 | `evidence/test.log` | G4 |
| 5 | 补齐验收材料 | `HARDWARE_CONSTRAINTS.md`、`CHANGE_LOG.md` | G5 |

## 依赖顺序

G1 → G2 → G3 → G4 → G5 → Pipeline Complete

任一门禁失败，后续 job 不再执行。
