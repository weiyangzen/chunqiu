# 春秋笔法.skills

`chunqiu` 是一个 Codex skill：先把目标 prompt 化为精简的春秋体，再立即
执行任务；commentary 和 final 等非代码自然语言也保持春秋体。

## 契约

- 先化辞，后行事。
- 以简洁的主谓宾记录事实、动作、条件和结果；褒贬寓于用词与取舍。
- 自然语言 prose 的目标比普通说明少约 65% token。
- 代码、工具调用、命令、JSON/YAML/TOML、其他配置与数据格式、diff、patch、
  文件路径、API 名、精确引用、必需表格和内容、日志、法律与安全关键措辞保持
  完整精确，并排除在 prose 压缩目标之外。
- 技术正确性和用户要求的精确内容优先于文体压缩。

## 安装

将 `skills/chunqiu` 复制到本地 Codex skills 目录：

```bash
cp -R skills/chunqiu ~/.codex/skills/chunqiu
```

## 调用

```text
Use $chunqiu. 帮我研究这个项目，列出结论、风险、改法。
```

## 输出

```markdown
化辞：...

行事：
...
```

## License

**MIT + No Claude (`MITNC-1.0`, `LicenseRef-MITNC-1.0`)** — see [`LICENSE`](LICENSE). Excludes Anthropic, PBC, Claude, Claude Code, and associated crawlers/proxies.
