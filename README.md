# Sales Discovery · 销售需求调研

面向 B2B 销售、售前顾问和 AI 解决方案团队的中文 Agent Skill。输入客户背景或脱敏会议纪要，得到访谈提纲、商机判断、成本测算和试点交接建议。

[下载 v1.0.0](https://github.com/Kittenyi/sales-discovery/releases/download/v1.0.0/sales-discovery.zip) · [阅读 SOP](references/sop.md) · [复制调研表](assets/report.md) · [查看完整案例](references/example.md)

## 一通电话便宜了，获客就更省钱吗？

试试把这段虚构纪要交给 Skill。

> $sales-discovery 人工组拨打 2,000 次，总成本 2,400 BRL，七天内销售接受了 60 条去重线索。新供应商报价每次拨打 0.70 BRL，线路费和复核费另计。业务主管想直接换供应商。你建议怎么做？

**第一轮应先补充调研。** 人工组每条合格线索成本为 40 BRL。新方案拨打同样次数需要 1,400 BRL 基础费，还缺附加费和销售认可的线索数。

> 补充数据。新组同期拨打 2,000 次，全部附加费合计 400 BRL，按相同标准确认 60 条合格线索。试点要求单位成本至少降低 15%，且没有违规联系已拒绝的客户。拒联核查还没完成。

| 复核项 | 人工组 | 新方案 |
| --- | ---: | ---: |
| 总成本（BRL） | 2,400 | 0.70 × 2,000 + 400 = 1,800 |
| 合格线索（条） | 60 | 60 |
| 每条成本（BRL） | 40 | 30 |

**第二轮应更新判断。** 单位成本下降 25%，达到成本目标。拒联核查仍未完成，暂不能宣布试点通过。以上为示例推导，实际输出取决于所用模型。

## 安装到 Codex

本仓库根目录就是 Skill。下载 ZIP 后解压，把含有 `SKILL.md` 的 `sales-discovery` 文件夹放到个人技能目录。macOS 或 Linux 用户也可以用 Git 安装。

```sh
skills_dir="${CODEX_HOME:-$HOME/.codex}/skills"
mkdir -p "$skills_dir"
git clone https://github.com/Kittenyi/sales-discovery.git "$skills_dir/sales-discovery"
```

重新打开 Codex，在新对话中输入 `$sales-discovery`。如果已有同名目录，先检查是否保留了自己的修改，避免覆盖。

## 四种用法

| 场景 | 可直接复制的提示词 |
| --- | --- |
| 会前准备 | $sales-discovery 明天和一家电商客服团队聊模型 API，只有 20 分钟。帮我准备三个最重要的问题和追问分支。 |
| 销售陪练 | $sales-discovery 请扮演只关心单价的采购负责人。每次回答我一个问题，结束后指出我漏问了什么。 |
| 会后分析 | $sales-discovery 根据下面的脱敏转写，区分客户原话和销售推断，列出决定是否继续推进的证据。 |
| 试点交接 | $sales-discovery 把上述信息整理成给解决方案架构师的交接单，标出验收指标、数据权限和待确认项。 |

## 数据与使用边界

本包只含指令、模板和文档，无需启动服务器。所用 AI 工具负责模型调用和数据处理。提交前请移除姓名、电话、密钥和无权分享的商业信息。对外报价、成本和承诺需人工复核。Skill 不自动联系客户或写入 CRM。

欢迎在 Issues 中提交虚构或脱敏案例，说明输入、实际判断和预期判断。

[MIT License](LICENSE) · [Kittenyi](https://github.com/Kittenyi)
