# 抖音算法操盘手（Agent Skill）

> 一套算法原生、实战导向的抖音短视频营销方法体系。不是文案模板库，是"怎么判断、怎么诊断、怎么重建"的操盘大脑。

**核心信条**：一个脚本不是因为完整而赢，是因为它能活过前 3 秒。

一个 `SKILL.md`（大脑/路由）+ 7 份按需加载的 `references/`（详细规则）。遵循通用 Agent Skill 规范，换电脑、换 AI 工具都能用。

---

## 📁 目录结构

```
douyin-algorithm-operator/
├── SKILL.md                              # 主入口：铁律/路由/5大协议/门控/红线
└── references/
    ├── command-center.md                 # 中控台协议：启动顺序/引用规则/工具层/输出格式
    ├── douyin-operator-methodology.md    # TikTok v2.0 4阶段管道 + 互动权重 + 40/30/20/10矩阵
    ├── hook-examples.md                  # 14 钩子模式 Tier 分级 + 案例
    ├── script-quality-rubric.md          # 5 维脚本评分标准
    ├── traffic-level-model.md            # 流量层级 + Phase0 + 限流模型
    ├── humanizer-rules.md                # 7 大死亡气味 + 5 类人设语言（去AI味）
    └── html-strategy-template.md         # HTML 策略报告模板（黑金主题）
```

> 设计原则：主文件轻，详细规则按需读取，不一次性灌满上下文。

---

## 🚀 安装到不同 AI 工具

整个 `douyin-algorithm-operator/` 目录复制过去即可。下面是各工具的放置位置：

### Claude Code
```bash
# 项目级（仅当前项目）
cp -r douyin-algorithm-operator/ your-project/.claude/skills/

# 或个人全局（所有项目）
cp -r douyin-algorithm-operator/ ~/.claude/skills/
```
重启后自动识别 `SKILL.md` 的 frontmatter。

### OpenAI Codex / ChatGPT（AGENTS.md 体系）
把本技能作为项目知识纳入：
```bash
cp -r douyin-algorithm-operator/ your-project/skills/
```
在项目的 `AGENTS.md` 里加一行引用：
```markdown
处理抖音相关任务时，先读取 skills/douyin-algorithm-operator/SKILL.md 并遵循其协议。
```

### Cursor
```bash
cp -r douyin-algorithm-operator/ your-project/.cursor/skills/
```
或在 Cursor Settings → Rules 中把 `SKILL.md` 内容加入项目规则。

### WorkBuddy / CodeBuddy
```bash
# 用户级（推荐，所有项目可用）
cp -r douyin-algorithm-operator/ ~/.workbuddy/skills/

# 或项目级
cp -r douyin-algorithm-operator/ your-project/.workbuddy/skills/
```

### 其他工具（通用做法）
任何能读取本地 Markdown 的 AI 工具，把 `SKILL.md` 放进它的 skills/rules 目录；或直接在对话里说：
> "读取 SKILL.md，从现在起按抖音算法操盘手的协议工作。"

Windows PowerShell 用户把 `cp -r` 换成 `Copy-Item -Recurse`。

> **兼容性提示**：`SKILL.md` 的 `name` 字段为品牌名「抖音算法操盘手」，WorkBuddy/CodeBuddy 等工具原生支持。若目标工具（如 Claude Code 官方规范）要求 `name` 必须是小写英文连字符，把该字段改为 `douyin-algorithm-operator` 即可，其余内容无需改动——标题与 description 中已保留中文品牌名。

---

## ✅ 验证是否安装成功

对 AI 工具说任意一句：
- "帮我诊断这条抖音脚本"
- "前3秒钩子怎么写"
- "完播率卡在 300 播放怎么办"

如果它开始按"诊断-重建"协议、引用钩子 Tier 分级、给出数据门控判断，说明技能已生效。

---

## 🧭 使用方式

技能是**被动触发**的：命中场景自动加载。你也可以显式指定：
- "用抖音算法操盘手的协议，帮我看这个脚本"
- "按 5 维评分标准给这条文案打分"
- "走限流诊断流程查一下我账号"

详细路由规则见 `SKILL.md` 第三节，或直接让 AI 读 `references/command-center.md`。

---

## 📝 版本

- v1.0.0 — 从「抖音算法操盘手」工作站抽炼方法体系，跨工具通用化
