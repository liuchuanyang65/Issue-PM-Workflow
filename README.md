# issue-investigator

排查问题工作流 Skill，适用于 Claude Code 和 Codex。

## 功能

针对以下五类场景，引导结构化排查并输出产品逻辑文档：

| 场景 | 说明 |
|------|------|
| 线上 Bug | 功能异常、页面报错、用户反馈异常行为 |
| 业务数据异常 | 数据不对、字段值异常、统计偏差 |
| 系统性能问题 | 响应慢、接口超时、资源占用异常 |
| 用户投诉 | 用户反馈的体验或流程问题 |
| 现有逻辑盘点 | 主动梳理某功能的当前实现逻辑 |

## 工作流程

```
识别用意
  → 确认范围（项目 → 模块 → 页面 → 功能点）
  → 动态决定追踪路径（前端 / 后端 / 都追）
  → 输出逻辑文档（HTML 格式，产品视角）
  → 用户确认 → 存入 product-docs/
```

## 安装

**Claude Code**
```bash
mkdir -p ~/.claude/skills/issue-investigator
curl -o ~/.claude/skills/issue-investigator/SKILL.md \
  http://git.polarisaspire.com:31000/lcy65/Issue-PM-Workflow/raw/branch/main/SKILL.md
```

**Codex**
```bash
mkdir -p ~/.codex/skills/issue-investigator
curl -o ~/.codex/skills/issue-investigator/SKILL.md \
  http://git.polarisaspire.com:31000/lcy65/Issue-PM-Workflow/raw/branch/main/SKILL.md
```

或者直接 clone 后复制：
```bash
git clone http://git.polarisaspire.com:31000/lcy65/Issue-PM-Workflow.git
cp -r Issue-PM-Workflow ~/.claude/skills/issue-investigator
# Codex 同步
cp -r Issue-PM-Workflow ~/.codex/skills/issue-investigator
```

## 使用

在 Claude Code 或 Codex 中输入：

```
/issue-investigator
```

然后描述你的问题，skill 会主动引导你逐步确认范围，再开始排查。

## 输出文档规范

- **格式**：HTML，面向产品人员，无代码片段
- **正文**：逻辑说明 / 相关字段 / 字段来源 / 字段去向 / 代码位置 / 流程图
- **底部**：问题记录区（累积追加，不新建文档）
- **存储**：`product-docs/{模块}/`，按业务模块归档

## product-docs 目录结构

```
product-docs/
├── _shared/              # 公共样式（按前端项目分）
├── pages/                # 1:1 还原的前端页面（按前端项目分）
├── order/                # 订单
├── after-sale/           # 售后
├── item/                 # 商品
├── cart/                 # 购物车
├── promotion/
│   ├── coupon/           # 优惠券
│   ├── seckill/          # 秒杀
│   └── old-to-new/       # 以旧换新
├── review/               # 评价
├── payment/              # 支付
├── user/                 # 用户
└── index.html            # 导航首页
```
