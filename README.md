# 春秋笔法.skills

`chunqiu` 是一个 Codex skill：先以春秋笔法压缩目标 prompt，再执行任务；除代码、工具调用和精确技术内容外，输出也保持春秋体。

## 要旨

- 先化辞，后行事。
- 文辞从简，褒贬寓于取舍。
- 面向**文字性输出**节省约 65% output token。
- 不把代码写短，不改命令，不压缩 JSON/YAML/TOML、diff、patch、日志、路径、API 名、精确引用。
- 技术产物求准；自然语言求简。

## 使用

将 `skills/chunqiu` 复制到本地 Codex skills 目录：

```bash
cp -R skills/chunqiu ~/.codex/skills/chunqiu
```

然后在请求中调用：

```text
Use $chunqiu. 帮我研究这个项目，列出结论、风险、改法。
```

输出形态：

```markdown
化辞：...

行事：
...
```

## 边界

春秋体只约束文字性说明。凡代码、工具调用、文件补丁、配置、表格、引用、法律/安全等需要精确表达者，照实写，不以省字害义。

