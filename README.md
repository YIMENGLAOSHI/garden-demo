# garden-demo · 端到端演示


> [!NOTE]
> **📌 仓库状态** · 🟢 活跃 · `Markdown` · 最近推送 2026-12-11 · 8 次提交 · **门户与治理**
> 🏠 [账户主页](https://github.com/yimeng2026) ｜ 🗂 [全目录 garden-index](https://github.com/yimeng2026/garden-index) ｜ 📜 [运营登记 garden-registry](https://github.com/yimeng2026/garden-registry)

> **场景**：G3 忆阻器线发现「用 HfO₂ 在 250 μS 限流下，器件可区分状态数 ≥ 8」。
> 本演示走完 C1→C2→H9→K4 全链路。

---

**完整目录**：[garden-index](https://github.com/yimeng2026/garden-index)
**依赖**：C1-C5 契约见 [garden-stage-gate](https://github.com/yimeng2026/garden-stage-gate)

---

**跨线连接层**：[映射表](https://github.com/yimeng2026/garden-crosswalk) · [领域模板](https://github.com/yimeng2026/garden-templates) · [端到端演示](https://github.com/yimeng2026/garden-demo) · [总索引](https://github.com/yimeng2026/garden-index)

---

## 仓库档案

| 项 | 值 |
|---|---|
| 一句话定位 | 端到端演示：一条完整主张从提出→预注册→实验→判 null→登记→元审计 |
| 所属体系 | 门户与治理 |
| 主语言 | Markdown |
| 提交 / 最近推送 | 8 次提交 / 2026-12-11 |
| 当前状态 | 🟢 活跃 |
| 根目录内容 | `LICENSE` `NOTICE.md` `docs/` |

> 本仓公开的是**方法、模板与可核对记录**，不是既成结论。判定与数字以带锚点的 `docs/` 记录为准；未经外部复核的主张一律默认 **Suspended**，编译或自检通过不等于语义正确。

**花园运营层**：[状态登记](https://github.com/yimeng2026/garden-registry) · [证据链（已归档→registry）](https://github.com/yimeng2026/garden-registry) · [自我审计（已归档→registry）](https://github.com/yimeng2026/garden-registry) · [总索引](https://github.com/yimeng2026/garden-index)

## 目录说明

| 目录 | 用途 |
|---|---|
| `docs/` | 端到端演示：从预注册到五态判定的 6 步完整走查 |

## 复现命令

```bash
# 演示文档结构自检（与 CI 一致）
python3 - <<'PY'
text = open("docs/端到端演示.md", encoding="utf-8").read()
fence = chr(96) * 3  # 避免在 README 代码块里出现三反引号
for step in ("## 第 1 步", "## 第 2 步", "## 第 6 步"):
    assert step in text, "missing %s" % step
assert fence + "json" in text, "missing json example"
print("demo doc OK")
PY
```

未在本机验证：无。
