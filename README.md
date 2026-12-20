# lin-pkg-template

Official GitHub template repository for creating and publishing a [Lin](https://github.com/linlang-dev/lin) community package under [`lin-community`](https://github.com/lin-community).

用于创建与发布 [Lin](https://github.com/linlang-dev/lin) 社区包的官方 GitHub 模板仓库。

[English](#english) | [简体中文](#简体中文)

---

## English

### Quick Start

1. Click **Use this template** on GitHub (or clone this repository) to create your new package repository.
2. Rename the package:
   - Edit `lin.toml`: update `name`, `description` (single line, ≤500 chars), `description_zh` (single line, ≤500 chars), `version`, and `license`. The template already sets `lin = ">=0.18.0"` as the minimum toolchain version; adjust it only if your package needs a different minimum.
   - Rename `src/my_pkg.lin` and `src/my_pkg_test.lin` to match your package name (for example, `src/foo.lin` and `src/foo_test.lin`), and implement your library API and tests.
   - Replace this `README.md` with your package documentation and usage examples.
3. Run local checks:

```bash
lin fmt -w                   # Format Lin source files
lin fmt --check              # Verify formatting
lin check --deny-warnings    # Type-check with warnings treated as errors
lin test                     # Run unit tests
```

### Repository Layout

```text
.
├── .github/workflows/ci.yml # CI: install latest Lin, fmt/check/test
├── .gitattributes           # Enforce LF line endings
├── .gitignore               # Ignore .lin/ and build artifacts
├── LICENSE                  # Apache-2.0
├── README.md                # Package documentation
├── lin.toml                 # Package manifest
└── src/
    ├── my_pkg.lin           # Library source
    └── my_pkg_test.lin      # Unit tests (@file:When(BuildTarget.IS_TEST))
```

### Publishing to the Lin Package Index

1. Ensure `lin fmt --check`, `lin check --deny-warnings`, and `lin test` all pass.
2. Run a dry run first:
   ```bash
   lin publish --dry-run
   ```
3. Publish a tagged release and register your repository in the [Lin Package Index](https://linlang-dev.github.io/packages/):
   ```bash
   lin publish
   ```

---

## 简体中文

### 快速开始

1. 在 GitHub 上点击 **Use this template**（或克隆本仓库）创建你的新包仓库。
2. 重命名包：
   - 修改 `lin.toml`：更新 `name`、`description`（单行，≤500 字符）、`description_zh`（单行，≤500 字符）、`version` 与 `license`。模板已预置 `lin = ">=0.18.0"` 作为最低工具链版本，仅在需要其他最低版本时调整。
   - 将 `src/my_pkg.lin` 与 `src/my_pkg_test.lin` 重命名为你的包名（例如 `src/foo.lin` 与 `src/foo_test.lin`），编写库代码与单元测试。
   - 将本 `README.md` 替换为你的包文档与使用示例。
3. 本地格式化、检查与测试：

```bash
lin fmt -w                   # 格式化 Lin 源码
lin fmt --check              # 检查代码格式
lin check --deny-warnings    # 类型检查并将警告视为错误
lin test                     # 运行单元测试
```

### 目录结构

```text
.
├── .github/workflows/ci.yml # CI：安装最新 Lin 并执行 fmt / check / test
├── .gitattributes           # 统一强制 LF 换行
├── .gitignore               # 忽略 .lin/ 与构建产物
├── LICENSE                  # Apache-2.0 许可证
├── README.md                # 包说明文档
├── lin.toml                 # 包清单文件
└── src/
    ├── my_pkg.lin           # 库模块源码
    └── my_pkg_test.lin      # 单元测试（@file:When(BuildTarget.IS_TEST)）
```

### 发布到 Lin 包索引

1. 确保 `lin fmt --check`、`lin check --deny-warnings` 与 `lin test` 全部通过。
2. 先执行预检查：
   ```bash
   lin publish --dry-run
   ```
3. 推送版本标签并将仓库注册到 [Lin 包索引](https://linlang-dev.github.io/packages/)：
   ```bash
   lin publish
   ```

## License

[Apache-2.0](LICENSE)
