# 情感人格测评 · Emotion Persona Quiz

基于多个被广泛使用的心理学量表框架，做成的纯前端自评工具。**全部题目、计分与结果都在浏览器本地运行，不上传任何数据。**

## 三个版本

| 版本 | 文件 | 题量 | 时长 | 内容 |
|---|---|---|---|---|
| 精简版 | `brief.html` | 36 | 约 4 分钟 | 六维速测，去掉反向题与交叉验证题 |
| 旗舰版 | `flagship.html` | 84 | 约 12 分钟 | 依恋 + 大五深度报告 |
| 多维版 | `multidimensional.html` | 113 | 约 18 分钟 | 章节内随机题序、9 组交叉验证、作答可信度检测、中途可保存进度 |

## 测量框架

- **成人依恋（ECR / 四类型模型）** — 依恋焦虑 × 依恋回避 → 安全型 / 焦虑型 / 回避型 / 恐惧型
- **爱情风格（Lee 六型 / LAS）** — 激情 Eros、游戏 Ludus、友伴 Storge、占有 Mania、实用 Pragma、奉献 Agape
- **冲突处理（Thomas–Kilmann + Gottman 四骑士）** — 合作 / 妥协 / 竞争 / 回避 / 迁就，以及批评与冷战风险
- **爱的语言（Chapman）** — 肯定言语 / 精心时刻 / 服务行动 / 礼物 / 身体接触（呈现为偏好组合）
- **恋爱信念（Knee 内隐理论）** — 命运信念 vs 成长信念
- **大五人格（OCEAN）** — 开放性 / 尽责性 / 外向性 / 宜人性 / 神经质

> 题目为按上述量表的测量思路自行撰写，非原始量表条目；本工具为娱乐与自我了解用途，不构成心理学诊断或医疗建议。

## 主要参考

- Hazan, C., & Shaver, P. (1987). *JPSP, 52*(3), 511–524.
- Bartholomew, K., & Horowitz, L. M. (1991). *JPSP, 61*(2), 226–244.
- Fraley, R. C., Waller, N. G., & Brennan, K. A. (2000). *JPSP, 78*(2), 350–365.
- Lee, J. A. (1973). *The Colors of Love*. ｜ Hendrick, C., & Hendrick, S. (1986). *JPSP, 50*(2), 392–402.
- Gottman, J. M. — Four Horsemen（批评 / 蔑视 / 防御 / 冷战）
- Thomas, K. W., & Kilmann, R. H. — Thomas–Kilmann Conflict Mode Instrument
- Chapman, G. (1992). *The Five Love Languages*.
- Knee, C. R. (1998). Implicit theories of relationships. *Personal Relationships, 5*, 1–15.
- Goldberg, L. R. (1990). *JPSP, 59*(6), 1216–1229.
- Soto, C. J., & John, O. P. (2017). *Journal of Research in Personality, 68*, 69–81.

## 部署

纯静态站点，无需构建：

- GitHub Pages：仓库 Settings → Pages → 选择 `main` 分支根目录即可
- 或任意静态托管（Netlify / Vercel / Cloudflare Pages）：直接把本目录作为发布目录

## License

个人创作项目，仅供学习与自我了解使用。
