# lin-pkg-template

Official GitHub template repository for creating and publishing a [Lin](https://github.com/linlang-dev/lin) community package under [`lin-community`](https://github.com/lin-community).

用于创建与发布 [Lin](https://github.com/linlang-dev/lin) 社区包的官方 GitHub 模板仓库。

[English](#english) | [简体中文](#简体中文)

---

## English

### Quick Start

1. Click **Use this template** on GitHub (or clone this repository) to create your new package repository.
2. Rename the package:
   - Edit `lin.toml`: update `name`, `description` (single line, ≤160 chars), `description_zh` (single line, ≤80 chars), `version`, and `license`.
   - Rename `src/my_pkg.lin` and `src/my_pkg_test.lin` to match your package name (for example, `src/foo.lin` and `src/foo_test.lin`), and implement your library API and tests.
   - Replace this `README.md` with your package documentation and usage examples.
3. Run local checks:

```bash
lin fmt -w .                 # Format Lin source files
lin fmt --check .            # Verify formatting
lin check --deny-warnings .  # Type-check with warnings treated as errors
lin test --no-cache -v .     # Run unit tests
```

### Repository Layout

```text
.
├── .github/workflows/ci.yml # CI: Lin 0.21.0, fmt/check/test/--race on Ubuntu & Windows
├── .gitattributes           # Enforce LF line endings
├── .gitignore               # Ignore .lin/ and build artifacts
├── LICENSE                  # Apache-2.0
├── README.md                # Package documentation
├── lin.toml                 # Package manifest
└── src/
    ├── my_pkg.lin           # Library source
    └── my_pkg_test.lin      # Unit tests (@file:When(BuildTarget.IS_TEST))
```

CI runs `lin fmt --check .`, `lin check --deny-warnings .`, `lin test --no-cache -v .` (and `--race` on Linux) on Ubuntu and Windows with Lin `0.21.0`. Automatic CI omits `macos-latest` to avoid GitHub-hosted ARM64 queue cancellations; verify macOS locally on Apple Silicon before publishing. FFI or Apple-specific packages can add an optional `workflow_dispatch` macOS job.

### Publishing to the Lin Package Index

1. Ensure `lin fmt --check .`, `lin check --deny-warnings .`, and `lin test --no-cache -v .` all pass.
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
   - 修改 `lin.toml`：更新 `name`、`description`（单行，≤160 字符）、`description_zh`（单行，≤80 字符）、`version` 与 `license`。
   - 将 `src/my_pkg.lin` 与 `src/my_pkg_test.lin` 重命名为你的包名（例如 `src/foo.lin` 与 `src/foo_test.lin`），编写库代码与单元测试。
   - 将本 `README.md` 替换为你的包文档与使用示例。
3. 本地格式化、检查与测试：

```bash
lin fmt -w .                 # 格式化 Lin 源码
lin fmt --check .            # 检查代码格式
lin check --deny-warnings .  # 类型检查并将警告视为错误
lin test --no-cache -v .     # 运行单元测试
```

### 目录结构

```text
.
├── .github/workflows/ci.yml # CI：Lin 0.21.0，Ubuntu & Windows 上执行 fmt / check / test / --race
├── .gitattributes           # 统一强制 LF 换行
├── .gitignore               # 忽略 .lin/ 与构建产物
├── LICENSE                  # Apache-2.0 许可证
├── README.md                # 包说明文档
├── lin.toml                 # 包清单文件
└── src/
    ├── my_pkg.lin           # 库模块源码
    └── my_pkg_test.lin      # 单元测试（@file:When(BuildTarget.IS_TEST)）
```

CI 使用 Lin `0.21.0` 在 Ubuntu 与 Windows 上执行 `lin fmt --check .`、`lin check --deny-warnings .` 与 `lin test --no-cache -v .`（Linux 额外执行 `--race`）。自动 CI 不包含 `macos-latest`，以避免 GitHub 托管 ARM64 runner 队列取消；macOS 请在发布前于本地 Apple Silicon 上验证。FFI 或 Apple 专用包可按需添加 `workflow_dispatch` 手动触发的 macOS job。

### 发布到 Lin 包索引

1. 确保 `lin fmt --check .`、`lin check --deny-warnings .` 与 `lin test --no-cache -v .` 全部通过。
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
