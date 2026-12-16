# 领域文档

采用单一领域文档布局（single-context）：根目录 `GLOSSARY.md` 与 `docs/adr/`。

## 探索前先读

- 根目录的 `GLOSSARY.md`
- `docs/adr/` 中与当前工作相关的架构决策

若上述文件尚未建立，静默继续当前工作即可，不要提示缺失或提前创建空文件；待术语或架构决策明确后，由 `domain-modeling` 按需创建并维护。

## 使用规则

- Issue、设计、测试与代码命名沿用 `GLOSSARY.md` 中的规范术语，避免飘移到近义词；若发现真实术语缺口，记录给 `domain-modeling`。
- 若方案与已有 ADR 冲突，显式指出对应 ADR 及重新讨论的理由，不得静默覆盖。
