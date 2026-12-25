# make-knowledge-cards

把文章提炼为可独立复习的知识卡片。遵循 Agent Skills 规范的开源 Skill，仅含 `SKILL.md` 与 `agents/openai.yaml`，无额外脚本。

## 解决什么问题

长文难复习，摘抄易冗重复。本 Skill 把一篇文章压缩为若干张结构统一的卡片：一卡一知识点，只取原文真正重要的内容，剔除重复，信息不足就少出几张，绝不编造凑数。

## 主要功能

- **输入**：用户直接粘贴的文章正文，或本地 `.md`、`.markdown`、`.txt` 文件。
- **输出**：通常 5–8 张卡片，数量服从实际知识点（不足 5 张按实际输出并说明，超过 8 个则精选最能代表主旨的 8 个并说明）。
- **卡片结构**：标题、核心知识、简明解释、例子或自测问题（后二者二选一）。
- **质量约束**：一卡一知识点、删除重复、不添加原文没有的信息、保留原文限定条件、输出语言跟随原文。
- **明确不支持**：网页抓取（URL）、PDF、Anki 导出格式、图形界面；无知识内容的标题、待办清单、日程备忘不生成卡片。

## 安装方法

本 Skill 不是可执行程序，安装即把目录放入 Agent Skills 的发现位置：

```bash
# 项目级（仅对当前项目生效）
mkdir -p .agents/skills
cp -r skills/make-knowledge-cards .agents/skills/

# 或个人级（全局生效）
mkdir -p ~/.agents/skills
cp -r skills/make-knowledge-cards ~/.agents/skills/
```

也可直接将仓库中 `skills/make-knowledge-cards/` 复制到所用 Agent 宿主的技能目录（如 Codex 的 `$CODEX_HOME/skills`）。目录结构：

```
skills/make-knowledge-cards/
├── SKILL.md              # 核心流程、卡片格式与硬性约束
└── agents/openai.yaml    # 界面展示名称、简介与默认提示词
```

## 使用方法

粘贴文章正文，或给出本地 Markdown / TXT 文件路径，要求生成知识卡片；在支持 `$skill` 调用的宿主中可用 `$make-knowledge-cards` 触发（其默认提示词已写入 `agents/openai.yaml`）。Skill 会先通读全文，再筛选、去重、逐卡撰写，并输出 Markdown 卡片。遇到不支持的输入时，会说明限制并请用户改用粘贴正文或 Markdown / TXT 文件。

## 输入输出示例

**输入**（粘贴正文，或指定文件）：

> 请把这篇文章整理成知识卡片：`./为什么 HTTPS 比 HTTP 安全.md`
>
> TLS 用对称加密保护正文数据：通信双方先协商出一把会话密钥，之后用这把密钥加密 HTTP 报文，第三方即使截获也读不懂。HTTPS 只保护传输过程，服务器本身被攻破时无能为力……

**输出**：

```markdown
# 知识卡片

> 来源：《为什么 HTTPS 比 HTTP 安全》｜共 2 张卡片
> 原文中彼此独立的知识点仅 2 个，按实际数量输出，不凑数。

## 卡片 1：对称加密保障机密性
- **核心知识**：HTTPS 用对称加密保护 HTTP 正文数据，使第三方即使截获也读不懂明文。
- **简明解释**：通信双方先协商出一把会话密钥，再用它加密 HTTP 报文。
- **例子或自测问题**：同一 Wi-Fi 下用抓包工具就能看到 HTTP 明文传输的密码和聊天内容。

## 卡片 2：HTTPS 仅保护传输过程
- **核心知识**：HTTPS 只保护传输过程，不保证绝对安全，也不负责存储安全。
- **简明解释**：服务器本身被攻破、或用户主动在钓鱼网站输入密码时，HTTPS 都无能为力。
- **例子或自测问题**：为什么"用了 HTTPS 就绝对安全"这一说法不对？
```

## 结构验证

使用官方 skill-creator 自带的 `quick_validate.py` 校验：

```bash
python <skill-creator>/scripts/quick_validate.py skills/make-knowledge-cards
# 输出：Skill is valid!
```
