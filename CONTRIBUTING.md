# 协作指南（Contributing）

**语言 / Language**：简体中文 | [繁體中文](CONTRIBUTING.zh-TW.md)

感谢参与显密文库公开文本仓的勘误协作。

## 提 PR 前请读

- **按对应底本选择 `zh-cn` 或 `zh-tw`**：简繁在上游分别维护，本仓按路径镜像，不要求只改简体。若同一内容需要双侧同步，请在 PR 说明两侧对应文件；少数 OpenCC 自转篇目的转换与勘误由维护者处理，贡献者无需自行跑转换管线。
- PR 请写明：文件路径、原文位置、修改依据（底本/刻本/出处链接优先）。
- 不接受大规模机器改写类 PR（重排、批量标点转换等）；此类需求请先开 issue 讨论。

## 维护者注意：PR 合并后必须回植上游内容源（关键闭环）

本仓内容不是在此直接维护的：文章正文维护于上游内容源，本仓由其定期发布。**若合并的 PR 改动未回植上游内容源，下次发布会把本仓的改动覆盖掉。**

正确流程：

1. 在本仓合并社区 PR；
2. 维护方把 PR 改动回植到上游内容源的对应文件，并完成上游验证；
3. 由维护方重新发布到本仓，使两侧一致。

请勿只在本仓改动而不回植——此类改动会在下次发布时丢失。

## 认领与联系

- 版权/权利相关：见 [README](README.md) 许可节，走 <https://www.xianmi.co/contribute/>。
- 其他问题：开 issue。

## English Summary

Contributions: PRs may target `zh-cn` or `zh-tw` with the corresponding source evidence. Both sides are maintained separately upstream and mirrored here; only a small subset of Traditional files is machine-converted via OpenCC plus errata rules, which maintainers handle. Maintainers: after merging a community PR, the change **must be back-ported to the upstream content source** before the next publication, otherwise it will be overwritten by the next publish. Details are in the Chinese text above.
