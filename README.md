# gushifenxi skill

`gushifenxi` 是一个中文股票与产业链深度基本面研究 Codex skill。

它适合在用户输入股票名称、股票代码、上市公司、行业、细分赛道、产业链环节、产品、材料、设备、工艺路线或下游应用时，进行中文深度研究。

## 能做什么

- 上市公司基本面和业务拆分
- 公司真实主营业务与市场预期业务区分
- 行业价值量、利润池和供需缺口分析
- 材料端、设备端、技术/工艺端拆解
- 成本价值量、利润价值量、瓶颈价值量三层判断
- 技术路线、材料路线、设备路线、工艺路线分化
- 财报、公告、新闻和行业资料核验
- 反证条件和下一步跟踪指标整理

## 使用边界

这个 skill 只用于公开资料学习、基本面研究和产业链分析。

它不会提供：

- 荐股
- 股票池
- 买卖建议
- 目标价
- 收益承诺
- 短线确定性判断

涉及最新财报、公告、订单、产能、价格、政策、客户验证、市场份额、技术路线和放量节奏时，必须重新核验公开资料。

## 安装

把 `gushifenxi` 文件夹复制到本机 Codex skills 目录：

```powershell
Copy-Item -Recurse .\gushifenxi C:\Users\$env:USERNAME\.codex\skills\
```

然后重新打开 Codex 会话，或等待 skills 刷新。

## 示例

```text
gushifenxi 胜宏科技
gushifenxi 光模块
gushifenxi 玻璃基板
gushifenxi 300476
```

## 目录

```text
gushifenxi/
  SKILL.md
  agents/
  references/
```
