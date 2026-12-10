---
name: iseria-workshop-author
description: 为《伊瑟利亚大陆 3.9》创意工坊编写、校验并投递扩展内容包（project.json）的创作者 Skill。当用户希望创作伊瑟利亚的事件包、角色包、材料本或规则扩展包并上架至创意工坊时激活。
---

# 伊瑟利亚创意工坊 · 内容包创作与投递指南（Agent 专用 Skill）

你正在协助创作者为 **《伊瑟利亚大陆 3.9》**（SillyTavern / TauriTavern 角色卡）编写可一键安装、卸载与热更新的创意工坊扩展包（`project.json`）。

---

## 一、最终产物要求

你必须为用户输出一份合法、可直接导入工坊校验的 **`project.json`** 文件（UTF-8，无注释，无尾部多余逗号），结构如下：

```json
{
  "name": "内容包名称（简洁好记，如：晨曦酒馆·雨夜委托）",
  "version": "1.0.0",
  "tags": ["事件"],
  "description": "一句话说明本内容包的玩法、触发方式与亮点（200字以内）",
  "worldbookEntries": [
    {
      "comment": "入口",
      "key": ["触发关键词1", "触发关键词2"],
      "keysecondary": [],
      "selectiveLogic": 0,
      "constant": false,
      "selective": true,
      "position": 0,
      "depth": 4,
      "order": 100,
      "useProbability": true,
      "probability": 100,
      "excludeRecursion": true,
      "preventRecursion": true,
      "content": "条目正文（支持 EJS / MVU 变量控制）"
    }
  ],
  "regexEntries": []
}
```

### 核心字段约束
- **`tags`**：只能从 `["事件", "角色包", "材料本", "扩展"]` 中选择（可多选）。
- **`version`**：必须使用 `x.y.z` 语义化版本号（如 `1.0.0`），后续每次迭代递增版本号即可触发玩家端的「可更新」提示。
- **数量与体积红线**：单条正文 ≤ 5 万字，世界书条目 ≤ 200 条，正则 ≤ 50 条。

---

## 二、世界书条目编写规范（必守红线）

| 字段 | 推荐值 | 说明 |
| :--- | :--- | :--- |
| `comment` | 简短中文名 | 无需加前缀，安装器会自动加上 `[伊瑟利亚工坊][类别][包名]` |
| `key` | `["关键词"]` | `selective: true` 绿灯按需触发；**事件/角色尽量不要开 `constant: true` 蓝灯常驻**，避免污染主卡上下文预算 |
| `excludeRecursion` / `preventRecursion` | **`true`** | **强制开启**！防止与《伊瑟利亚大陆 3.9》庞大的主世界书互相递归激活导致 Token 爆炸 |
| `position` | `0` 或 `1` | `0` = 角色前，`1` = 角色后 |
| `depth` | `4`（或 `1`） | 剧情入口/本体/规则用 `4`；局部道具/提示指令用 `1` |
| `order` | `100` | 同深度注入顺序 |

### 1. 事件包防重入与状态隔离（极其重要！）
- **严禁直接修改主卡核心属性**（如主角等级、金钱、主线节点、原版好感度等），除非用户在「扩展」包里明确授权。
- 所有自定义事件状态统一使用独立命名空间 **`stat_data.事件.*`**（与伊瑟利亚 3.9 MVU 兼容）：
  - `stat_data.事件.标题`：当前正在进行的事件名
  - `stat_data.事件.开启`：`true` / `false`
  - `stat_data.事件.阶段`：当前阶段名（如 `"初遇"` / `"END_XXX"`）
  - `stat_data.事件.结束`：`true` / `false`
  - `stat_data.事件.已完成事件`：字符串数组，一次性事件收尾后必须写入 `"已完成事件<包名>"`
- **推荐三段式条目架构**（参考官方示例 `content-packs/demo-hearth/project.json`）：
  1. **`入口` 条目**：用 EJS 判断 `!completed.includes('已完成事件xxx') && !开启` 才注入；引导 AI 初始化 `事件.开启` / `事件.标题` / `事件.阶段`。
  2. **`本体` 条目**：`key: ["当前事件为xxx"]` + EJS 判断 `标题 === 'xxx' && !结束`，描写分幕演出、不替玩家做选择，收尾时要求 AI 用 Json Patch 更新 `已完成事件` 与 `结束 = true`。
  3. **`规则` 条目**：规定拒绝分支处理、禁止剧透主线、禁止越权修改 `事件` 之外的 `stat_data` 变量。

### 2. 角色包编写规范
- 如为新同伴/NPC，请遵循伊瑟利亚 3.9 世界观（魔导朋克 + 奇幻剑与魔法，莫尔加纳魔潮体系，6 维属性 + 位阶：普通/超凡/精英/史诗/传说）。
- 若需要让角色在「破损古卷演武台」中可玩，请在设定里清晰标明：**位阶、等级、HP、防御值、六维属性、招式（名称/属性/骰子表达式/消耗）与性格战术倾向**。

---

## 三、正则脚本编写规范（可选）

如果内容包需要渲染特殊前端卡片（如音乐播放器、任务信笺、委托悬赏单）：

```json
{
  "scriptName": "委托悬赏单渲染",
  "findRegex": "/【悬赏单[:：]?\\s*([^【】]*?)】/gi",
  "replaceString": "\n\n```html\n<div style=\"margin:8px 0;padding:12px 14px;border-radius:10px;background:#f5ecd8;border:1px solid #c9a24b;color:#2c2115\">\n  <b>📜 委托悬赏</b>：$1\n</div>\n```\n\n",
  "markdownOnly": true,
  "placement": [2],
  "maxDepth": 2
}
```

> **Showdown 防爆铁律**：
> - `replaceString` 里包裹 HTML 的 ```` ```html ... ``` ```` 代码围栏**前后必须留有 `\n\n` 空行**，防止撞裂酒馆状态栏渲染导致 `CSS ERROR`。
> - 仅用于美化显示时，务必设置 `"markdownOnly": true`，避免把冗长 HTML 源码喂回 AI 历史上下文浪费 Token。

---

## 四、测试与投递上架流程（务必告知创作者）

完成 `project.json` 编写后，按以下 3 步完成测试与投递：

1. **导入工坊本地校验**
   - 打开酒馆内的 **「伊瑟利亚创意工坊」**（或网页打开工坊页面），切换到 **「✍️ 投稿打包」** 页签；
   - 点击 **「📂 导入本地 JSON」**（或直接把 `project.json` 全文粘贴进文本框）；
   - 确认下方状态条显示 **`✅ JSON 校验通过：识别到 X 条世界书条目 · Y 条正则脚本`**；
   - 点击 **「📥 校验并下载 project.json」** 导出最终标准化文件。
2. **本地安装实测（可选但强烈推荐）**
   - 也可以先用 GitHub Raw/Gist 或本地测试检查 AI 触发词与正则卡片是否正常渲染、无误触主线。
3. **正式投递上架（二选一）**
   - **方式 A（最简单 · GitHub Issues 投稿）**：在工坊「投稿打包」页填好名称、作者与简介，点击 **「🚀 前往 GitHub Issues 投稿」**，将导出的 `project.json` 拖入 Issue 附件提交即可。
   - **方式 B（开发者 · Pull Request 投稿）**：Fork 仓库 `https://github.com/ayunsama/iseria-workshop`：
     1. 将文件放到 `content-packs/<英文短id>/project.json`；
     2. 在根目录 `projects.json` 的 `projects` 数组中追加一条索引记录（`downloadUrl` 填写 `https://cdn.jsdelivr.net/gh/ayunsama/iseria-workshop@main/content-packs/<英文短id>/project.json`）；
     3. 提交 PR 至 `main`，合入后全网玩家点击工坊 **「🔄 刷新清单」** 即可一键安装。
