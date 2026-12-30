# Ponytail for Antigravity

**简体中文** | [English](./README.en.md)

让 **Antigravity** 像一位“怕麻烦但极其靠谱的资深工程师”一样写代码：**能复用就不重写，能用标准库就不装新包，只写刚好解决问题的最少代码**——同时不砍安全校验、错误处理和必要的测试。

> 本仓库基于开源项目 [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)（`v5.4.0`，MIT 协议）面向 **Antigravity** 精简适配：补全了插件卡片元数据、图标与 `rules/AGENTS.md` 全局常驻规则，全套仅 13 个静态文件（约 53 KB），装完即可在 Antigravity 里一键开关。

---

## 装完有什么效果？

1. **平时自动生效的“极简编码约束”**（来自 `rules/AGENTS.md`）
   - 写代码前先看现有代码和调用方，尽量复用，不搞没人要的抽象层、包装类和冗余配置；
   - 每次回复末尾会用 1～2 行交代：跳过/没检查的内容，以及需要注意的风险。
2. **7 个随时可调用的斜杠命令**（在对话框直接输入即可）：

| 命令 | 用来干什么（大白话） | 常见用法示例 |
| :--- | :--- | :--- |
| `/ponytail` | 切换当前对话的严格程度：`lite`（温和提醒）/ `full`（默认）/ `ultra`（会先质疑需求是否多余） | `/ponytail ultra` |
| `/ponytail-review` | 审查你刚改的代码或 PR：找 Bug、安全隐患、性能问题和多余代码 | `/ponytail-review` |
| `/ponytail-audit` | 给整个项目做一次全面体检，按严重程度排序列出问题 | `/ponytail-audit` |
| `/ponytail-debt` | 扫描代码里留下的 `shortcut:` 临时妥协注释，生成技术债清单 | `/ponytail-debt` |
| `/ponytail-gain` | 查看官方基准测试的精简效果数据卡片（只展示，不改代码） | `/ponytail-gain` |
| `/ponytail-task-to-pr` | 接收工单/Issue/文字或已有 PR，在独立分支与 worktree 中开发、提 PR 并用全新审查代理循环审查修复直到无问题（仅手动调用、绝不自动合并，依赖已登录的 `gh` CLI） | `/ponytail-task-to-pr #123` |
| `/ponytail-help` | 查看所有命令与模式说明速查卡 | `/ponytail-help` |

---

## 怎么安装（任选一种，1 分钟搞定）

### 方式一：下载压缩包直接解压（最推荐，不用装 Git）

1. 打开本仓库的 [Releases 页面](https://github.com/jklau98/ponytail-antigravity/releases)，下载最新的 `ponytail.zip`。
2. 打开 Antigravity 的全局插件目录（如果 `plugins` 文件夹还不存在，手动新建一个即可）：
   - **Windows**：打开文件资源管理器，在顶部地址栏粘贴以下路径并回车：
     ```text
     %USERPROFILE%\.gemini\config\plugins
     ```
   - **macOS / Linux**：路径为 `~/.gemini/config/plugins/`。
3. 把 `ponytail.zip` 解压到上述 `plugins` 目录里。

**解压后请核对目录层级（最容易踩坑的地方）：**

```text
✅ 正确（plugin.json 就在 plugins\ponytail 里面）：
...\.gemini\config\plugins\ponytail\plugin.json

❌ 错误（多套了一层 ponytail，Antigravity 识别不到）：
...\.gemini\config\plugins\ponytail\ponytail\plugin.json
```

---

### 方式二：一行命令安装（适合电脑已装 Git 的用户）

- **Windows（PowerShell）**：
  ```powershell
  git clone https://github.com/jklau98/ponytail-antigravity.git "$env:USERPROFILE\.gemini\config\plugins\ponytail"
  ```
- **macOS / Linux（终端）**：
  ```bash
  git clone https://github.com/jklau98/ponytail-antigravity.git ~/.gemini/config/plugins/ponytail
  ```

---

### 方式三：使用 Antigravity CLI（适合已装 `agy` 命令的用户）

```bash
agy plugin install https://github.com/jklau98/ponytail-antigravity
```

> **只想在单个项目生效？** 把整个 `ponytail` 文件夹放到该项目的 `.agents/plugins/ponytail/` 下即可，不影响其他项目。

---

## 怎么确认装好了？怎么开关？

1. 打开 Antigravity，点击左侧栏的 **Customizations（自定义）** → 切到 **Installed（已安装）**。
2. 看到 **Ponytail** 且开关为开启状态，就代表安装成功（如果没立刻刷新，新建一个对话或重启 Antigravity 即可）。
3. **一键开关**：在 **Installed** 页面关闭 **Ponytail**，会同时停用全局常驻规则和 7 个斜杠命令；需要时再打开即可。

---

## 常见自定义与问题（FAQ）

**1. 我只想要 7 个 `/ponytail-*` 命令，不想平时每轮对话都被常驻规则约束怎么办？**
删除插件目录下的 `rules/AGENTS.md` 文件即可，7 个技能命令仍可随时手动调用。

**2. 为什么 `/ponytail ultra` 换到新对话后又变回默认模式了？**
因为 Antigravity 的生命周期钩子格式与 Claude Code 不同，本插件未移植上游的持久化 Hooks 脚本，因此级别切换仅在当前对话内有效。

**3. 怎么更新？**
- 用 `git clone` 安装的：进入 `ponytail` 目录执行 `git pull`。
- 用压缩包安装的：重新下载新版 `ponytail.zip` 覆盖解压即可。

**4. 怎么卸载？**
在 Antigravity 的 **Customizations → Installed** 页面点击卸载，或直接删除 `plugins/ponytail` 整个文件夹即可（无残留配置）。

---

## 开源协议与致谢

- 原始规则与 7 个核心 Skill 来自 [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)（`v5.4.0`）。
- 本仓库沿用原项目 **MIT License**，详见 [LICENSE](LICENSE)。
