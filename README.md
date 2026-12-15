# Developer tools for code review and AI agents

[**Open the interactive guide**](https://mockingbird777.github.io/) · [中文导航](https://mockingbird777.github.io/?lang=zh) · [GitHub profile](https://github.com/mockingbird777)

Choose a task, explore a sample in your browser, then run the CLI on your own files. The six projects are maintained in separate repositories. Each has its own issue tracker, roadmap and usage guide.

| Task | Source and documentation | Browser demo | 中文指南 |
| --- | --- | --- | --- |
| [Review agent hooks](https://mockingbird777.github.io/?tool=hooktripwire&lang=en) | [HookTripwire](https://github.com/mockingbird777/hooktripwire) | [Compare two configurations ↗](https://mockingbird777.github.io/hooktripwire/) | [检查自动化钩子](https://github.com/mockingbird777/hooktripwire/blob/main/README.zh-CN.md) |
| [Trace agent retries](https://mockingbird777.github.io/?tool=spangarden&lang=en) | [SpanGarden](https://github.com/mockingbird777/spangarden) | [Trace the retries ↗](https://mockingbird777.github.io/spangarden/) | [追踪调用重试](https://github.com/mockingbird777/spangarden/blob/main/README.zh-CN.md) |
| [Map dependencies](https://mockingbird777.github.io/?tool=archlens&lang=en) | [ArchLens](https://github.com/mockingbird777/archlens) | [Explore the dependency map ↗](https://mockingbird777.github.io/archlens/) | [查看代码依赖](https://github.com/mockingbird777/archlens/blob/main/README.zh-CN.md) |
| [Investigate logs](https://mockingbird777.github.io/?tool=logloom&lang=en) | [LogLoom](https://github.com/mockingbird777/logloom) | [Explore the incident ↗](https://mockingbird777.github.io/logloom/) | [排查日志异常](https://github.com/mockingbird777/logloom/blob/main/README.zh-CN.md) |
| [Compare OpenAPI specs](https://mockingbird777.github.io/?tool=specsentinel&lang=en) | [SpecSentinel](https://github.com/mockingbird777/specsentinel) | [Inspect the contract diff ↗](https://mockingbird777.github.io/specsentinel/) | [比较 API 变更](https://github.com/mockingbird777/specsentinel/blob/main/README.zh-CN.md) |
| [Find skills & MCP tools](https://mockingbird777.github.io/?tool=task2tool&lang=en) | [Task2Tool](https://github.com/mockingbird777/task2tool) | [Try the search lab ↗](https://mockingbird777.github.io/task2tool/) | [查找 MCP 工具](https://github.com/mockingbird777/task2tool/blob/main/README.zh-CN.md) |

## Reproduce a sample

Use Node.js 20 or newer, npm and Git. Each command includes sample data and can run in an empty directory. The first run downloads the tool. ArchLens uses the demo on the main branch and writes `archlens-demo.html` in the current directory. The other examples use release tags and print results to the terminal.

### HookTripwire

```bash
npx --yes github:mockingbird777/hooktripwire#v0.3.0 --demo --map-hooks --fail-on none
```

7 findings, including 3 critical.

### SpanGarden

```bash
npx --yes github:mockingbird777/spangarden#v0.2.0 --demo
```

Two failures followed by recovery in 680 ms.

### ArchLens

```bash
npx --yes github:mockingbird777/archlens#main --demo
```

7 files, 6 dependencies, 2 cycles.

### LogLoom

```bash
npx --yes github:mockingbird777/logloom#v0.3.0 demo --precursors
```

19 events, 6 errors, 2 anomalies.

### SpecSentinel

```bash
npx --yes github:mockingbird777/specsentinel#v0.3.0 demo
```

17 changes, including 2 critical.

### Task2Tool

```bash
npx --yes github:mockingbird777/task2tool#v0.3.0 demo
```

2 matches across 8 resources.

## Work on this site

The site is a static page with no build step. To preview it, run the following command from the repository root and open [localhost](http://localhost:8000/).

```bash
python3 -m http.server 8000 --bind 127.0.0.1 --directory docs
```

- Edit [docs/index.html](docs/index.html) to update the English and Chinese text, task buttons, examples or links. Keep the command and its expected result in sync with the linked version.
- Check a [direct link in Chinese](https://mockingbird777.github.io/?tool=archlens&lang=zh) after refreshing. Test all six task buttons, the language switch and the copy button on desktop and mobile.
- Keep the public demo URLs in [docs/sitemap.xml](docs/sitemap.xml) and the project list in the page metadata up to date. The [Pages workflow](.github/workflows/pages.yml) deploys changes to the site from `main`.

If a tool helped you, star its repository so you can find it again. Please report tool-specific issues there with a small, redacted example.

[MIT license](LICENSE)
