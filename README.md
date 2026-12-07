# Python 可执行程序打包技能

指定一个 Python 入口，让 AI 将可执行程序和必要的配套资源整理到 `dist/`。交付时复制整个目录，不需要手动筛选文件。

## 使用方式

将 [`python-executable-packaging/`](./python-executable-packaging/) 放到你的 AI 助手支持的技能目录，或在会话中让助手读取 [`SKILL.md`](./python-executable-packaging/SKILL.md)。具体加载方式取决于所用工具。

例如：

> 使用 `python-executable-packaging`，将 `app.py` 打包给 Windows x64 使用。请先列出 `dist/` 的交付清单，等我确认后再打包。

默认生成一个适用于目标平台的可执行文件，不限定 `.exe`。必要的外部配置、模板等保留原来的相对路径；构建中间产物不进 `dist/`。例如：

```text
dist/
├── app.exe
└── config/
    └── default.json
```

## 什么时候需要确认

| 阶段 | 需要确认的内容 |
| --- | --- |
| 打包前 | 打包方式、成品名称、要保留的配套文件及其相对路径 |
| 删除前 | 本次构建实际产生、拟删除的文件或目录；没有要删的就跳过 |
| 验收前 | 执行哪个成品、具体命令及工作目录；同意后只简单运行一次 |

不做验收测试也可交付清单一致的 `dist/`，但会注明未执行验收测试。成品面向指定的操作系统和架构，并非同一份可执行文件可以跨平台运行。

## 目录说明

- [`python-executable-packaging/SKILL.md`](./python-executable-packaging/SKILL.md)：AI 助手使用的打包流程。
- [`AGENTS.md`](./AGENTS.md)：维护本仓库时遵循的约定。
