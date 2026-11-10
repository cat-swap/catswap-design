# D0014 docs 主题定制：品牌字体三元组 + Infima 全 token 映射
- 拍板：@black-cat，2026-11-10 09:12 `#cs:e2ce55bd 9e7e6802`（"我们也需要将文档页定制成我们自己的设计风格，不能用默认皮肤"→task #333，k3 派 g1）
- 决定：①字体三元组 body=Inter / display=Sora / mono=JetBrains Mono，docs 端先自托管（@fontsource，woff2 从本仓 origin 出），latin 子集 + CJK 走系统栈回退（fallback-cjk）；web 端暂沿用 D0004 系统栈，迁移另行立票，不得静默分叉。②Infima 生成器从「仅色」扩为全映射：字体/圆角（D0009 刻度，global=md 6px）/背景/文本/边框，docs 从单源消费。③docs 亮色默认维持 D0006（首页暗黑≠docs 暗）。
- 背景：boss 11-10 连问发现 docs=Docusaurus 出厂默认皮，与主产品零视觉同源；参照 docs.raft.build（VitePress+自研主题，同字体同设计系统，"读起来像同一家产品"）。
- 理由：系统栈=人人可用无身份（boss 原话「呆板的模板」）；三元组各司其职——Inter 正文可读性+tabular-nums（typography.numeric）、Sora 品牌辨识只在标题层、JetBrains Mono 代码原生；选型避开 Space Grotesk（=抄 Raft 的脸）与 system-ui（=回到默认皮）。CJK 不自托管：中文字体体积对 docs 收益不成比例，Raft 同样 latin 字体+CJK 系统回退。
- 影响面：tokens.json +typography.family；gen.ts infima 段扩展；catswap-docs 主题层（custom.css 组件样式+@fontsource 依赖）+ 重新生成的 generated-tokens.css；web 无强制变更（消费可选）。圆角消费受 D0009 约束（数据面板≤6px，docs 卡片 lg 8px 允许——docs 非数据面板语境）。
