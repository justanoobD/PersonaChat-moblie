[README.md](https://github.com/user-attachments/files/36553467/README.md)
# 人格对话（Persona Chat）

一个自用、不上架的 Android APK：在手机上导入人格 skill，填入 DeepSeek API Key 后直接对话。

**没有内置任何人格。** 首次启动是空白的，需要你自己导入 `.md` / `.txt` / `.json` / `.zip` 人格包。

## 功能

- 手机系统文件选择器导入人格 skill，不需要电脑
- 支持 `SKILL.md`、`.md`、`.txt`、`.json` 和 `.zip`
- ZIP 包自动读取 `SKILL.md`、`agents/openai.yaml` 显示名、`references/*.md` 参考资料
- 多个人格本地保存、切换、删除
- **人格工坊**：填写角色设定，让 AI 生成完整人格 skill，自动校验并加入人格选项
- **内置使用教程**：DeepSeek API 注册/申领、提示词模板、平台跳转和发布页入口
- **提示词编辑 / 复制**：查看并修改当前人格的完整提示词，复制按钮已整合在编辑页
- **提示词导出**：把当前提示词保存为手机里的 UTF-8 文本文件
- **修改当前角色名字**：只改显示名，不改提示词，不清空对话
- **AI 辅助修改提示词**：在编辑页用一句话让 AI 重写提示词
- **鱼八股拦截**：编辑或生成提示词时可追加 v2 规则块，包含完整硬/软词表并明确禁止破折号
- **AI 自然融入鱼八股**：结合原人格设定改写规则，允许正式引用、口癖等必要例外，不再生硬粘贴
- **工坊文本导入**：在人格工坊里直接粘贴提示词或 SKILL.md 文本，不必调用 AI 生成
- **长文本语 C**：输入框左侧「长」开启连续叙事，可一次输出较长的动作与对白
- **完整上下文保留**：未清除的对话会全部保存，可一直向上翻阅
- **同人格性格倾向**：同一人格可切换/生成不同性格，共用当前对话上下文
- **倾向可再编辑**：已有倾向提示词可见，可手动修改或让 AI 辅助修改
- **长期记忆**：AI 可将当前对话整理为记忆，记忆会作为提示词补充；清空对话后保留
- **人格包导出/导入**：把基础提示词、性格倾向、长期记忆一起打包为 JSON
- **每个人格独立保存对话**；切换人格不会清空记录
- **每个角色可单独设置头像**：点头像或设置里的「更换当前人格头像」
- **每个角色可单独设置聊天背景图**：设置里的「更换当前人格背景」
- DeepSeek 流式对话，可停止生成
- **深度思考开关**：输入框左侧「深」按钮，开启后使用 thinking + high effort
- 基础 Markdown 渲染（粗体、代码块、列表、链接）
- 对话历史本地保存，退出后可恢复
- API Key 使用 Android Keystore AES/GCM 加密保存
- 无服务器、无账号、无云同步，直连 `api.deepseek.com`

## 不包含

- 执行 skill 里的 Python/JS 脚本或工具调用
- 聊天图片、语音、文件上传
- 同一角色的多会话管理
- iOS、应用商店上架

## 安装

1. 把 `PersonaChat-2.7.apk` 传到 Android 手机。
2. 在文件管理器里点开 APK。
3. 如果系统提示，允许“安装未知应用”。
4. 安装后打开「人格对话」。

要求 Android 8.0（API 26）及以上。

### 从 1.0–2.6 升级

保持同一个包名和签名，直接覆盖安装即可。1.0 的单条历史记录会自动迁移到升级时当前选中的人格；独立对话、头像、背景、人格、提示词修改和性格倾向都会保留。

## 首次使用

1. 点右上角「设置」。
2. 填入 DeepSeek API Key（在 DeepSeek 开放平台创建）。
3. 模型默认 `deepseek-flash`；也可以改成 `deepseek-v4-pro`。
4. 点「导入人格 skill」，选择手机里的 `.md` / `.zip` 文件。
5. 导入成功后回到对话页，直接输入消息。

> API Key 只保存在本机，不会写进 APK，也不会经过第三方服务器。请求直接发往 DeepSeek。

## 导入格式

### 单文件

- `.md` / `.txt`：可带 YAML frontmatter，正文作为人格提示词。
- `.json`：支持 `name`、`description`、`prompt` / `system_prompt` / `instructions` 字段。

### ZIP 包

推荐结构：

```text
my-persona/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    └── canon.md
```

- 优先读取根目录或任意子目录的 `SKILL.md`。
- `name`、`description` 从 YAML frontmatter 读取。
- `agents/openai.yaml` 的 `display_name` 用作显示名。
- `references/*.md`、`references/*.txt` 会合并进系统提示词；其他脚本文件会保留在包里，但不会执行。

## 构建

环境：JDK 17、Android SDK（compileSdk 35、build-tools 35.0.0）。项目自带 Gradle 8.9 wrapper。

```powershell
$env:JAVA_HOME = "C:\Program Files (x86)\Android\openjdk\jdk-17.0.14"
$env:ANDROID_HOME = "C:\Program Files (x86)\Android\android-sdk"
.\gradlew.bat assembleRelease
```

输出：

```text
app/build/outputs/apk/release/app-release.apk
```

Release 已启用 R8 代码压缩和资源压缩；当前 APK 约 65 KB。后续如果继续加功能，可以优先检查有没有重复的大段字符串、未使用的资源和可合并的循环逻辑。

签名文件：项目根目录的 `keystore.jks`，alias `personachat`，store/key password 均为 `persona123`。这是自用签名，不需要上架；请妥善保存，后续升级 APK 需要同一个签名。源码分发包未放入签名密钥，如需覆盖安装请保留原工程的 `keystore.jks`。

## 更新日志

见 [CHANGELOG.md](CHANGELOG.md)。

## 实现说明

- 纯 Java + Android 平台控件，没有引入 AndroidX/Compose 依赖。
- `SkillParser` 不依赖 Android，可单独做解析烟雾测试。
- 深度思考默认关闭；打开后请求 `thinking: enabled` + `reasoning_effort: high`，只展示最终回复，不把思维链写进对话历史。
- 每个人格使用独立的 SharedPreferences 历史键；1.0 的旧 `history` 键会在首次加载时迁移。
- 未清除的对话会全部保存和展示；“发给 AI 的上下文”仍按约 24,000 字符自动截取，避免请求无限增长。
- 长文本模式通过追加“连续叙事”规则实现，可覆盖人格中“只回复 1–3 句”的限制。
- 同人格性格倾向是追加在基础提示词后的规则块；切换倾向共用同一份对话记录。
- 已生成的性格倾向可再次编辑：倾向提示词可见，支持手动修改和 AI 辅助修改；AI 结果先回填，保存后才生效。
- 长期记忆保存在人格数据里，作为提示词补充注入；清空对话只删消息，不删记忆。AI 整理会记住已处理的对话位置，每次只整理新增对话，并把已有记忆给 AI 做去重参考（每次最多约 60 条、12,000 字符）。
- 人格包 JSON 包含基础提示词、倾向和记忆，不包含本机头像/背景路径；导入会分配新 ID，从空对话开始。
- 鱼八股拦截规则使用可识别的开始/结束标记，编辑页可勾选追加，取消勾选并保存会移除。
- 鱼八股 v2 词表包含 78 条硬词、68 条软词，以及破折号、总结癖、穿帮自述等结构规则；旧 v1 块会在打开 App 或保存时替换。
- 鱼八股 v2 还限制长回答滥用空行、一句一段，以及“接下来/下一段/你想问什么”等预告。
- AI 自然融入必须逐项保留 78 条硬词和 68 条软词；如果输出漏掉词表或“不要每段空一行”，App 会自动补回完整规则。
- 回复完成后会自动折叠段间空行；只有提示词明确要求空行时才保留。普通模式约 2–3 句并限制输出 token。
- 自动去掉包裹整句/整段的双引号，并把“一句一行”合并为正常聊天段落。
- 人格工坊的「直接粘贴导入」支持原始提示词或 SKILL.md 文本，经 `SkillParser` 解析后保存。
- 提示词编辑页支持调用 AI 重写当前提示词；AI 输出经清理后回填编辑框，保存后才生效。
- 提示词编辑页的「导出」使用系统文件选择器创建 `text/plain` 文件，默认文件名 `<人格名>-提示词.txt`，UTF-8 编码。
- 头像和背景优先打开系统相册/照片选择器；设备没有可用相册时自动退回文件选择器。
- 头像压缩为 512px JPEG 后保存在 App 私有目录。
- 背景图同样从相册或文件选择器导入，压缩为最长边 1600px JPEG；聊天区叠加半透明遮罩保证文字可读。
- 人格工坊使用当前设置里的模型和 API Key，生成内容经 `SkillParser` 校验后写入本地人格列表；不会自动切换当前对话。
- 提示词编辑页直接修改本地人格的完整 system prompt；保存后从下一条消息开始生效，当前聊天记录不会清空。
- 内置教程页包含 DeepSeek API 注册/申领步骤、提示词模板、平台跳转、常见问题和发布页入口。

## 作者与发布页

- 作者：justanoob
- 发布页：https://github.com/justanoobD/PersonaChat-moblie
