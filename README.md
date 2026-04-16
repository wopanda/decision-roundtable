# decision-roundtable

一个“主持型圆桌会议” skill。

它解决的不是“多几个人发言”，而是把圆桌从：
- 多人并列发言

升级为：
- 主持收题
- 统一 Brief
- 定向对质
- 立场修正
- 裁决收敛
- 24 小时下一步

## 适合什么场景
- 要不要做
- 选哪条路
- 先做什么
- 多个方向难以取舍
- 不想只听各说各话，想看真正交锋

## 核心特点
1. **机制优先**：先修会议机制，再谈角色拟真
2. **渐进式披露**：主文件轻量，persona 细节按需读取
3. **明确裁决**：不以“各有道理”收尾
4. **可执行收口**：每轮都给 24h 下一步

## 目录结构

```text
decision-roundtable/
├── SKILL.md
├── README.md
├── LICENSE
├── .gitignore
└── references/
    ├── use-guide.md
    ├── test-prompts.md
    ├── progressive-disclosure.md
    ├── completeness-checklist.md
    └── personas/
        ├── source-map.md
        ├── munger.md
        ├── feynman.md
        ├── taleb.md
        ├── naval.md
        ├── musk.md
        └── maoxuan.md
```

## 怎么用
最自然的说法：
- 帮我开一轮圆桌会议
- 用圆桌会议帮我判断一下
- 我不要大家各说各话，要像真的在开会

如果想更稳一点，也可以说：
- 开一轮新版圆桌会议
- 用主持对质版圆桌帮我看这个问题

## 设计说明
- 主 `SKILL.md` 只保留入口、流程、协议、质量门
- 6 位 persona 的细节下沉到 `references/personas/*.md`
- 默认不一次性读取全部 persona，避免上下文膨胀
- 来源追溯见 `references/personas/source-map.md`

## 当前状态
这版已经可用；后续优化重点不在“修不修”，而在真实使用里的微调。
