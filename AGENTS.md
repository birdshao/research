# AI Agent GitHub Radar — 工程规范

<!-- BEGIN GUARDRAILS:v1 -->
## 蓝图 D：严格静态化 Python 管线规范

- **完整类型标注**：`scripts/` 与 `tests/` 中所有新增与修改的函数签名必须保留完整参数与返回值类型标注（兼容 Python 3.13）。
- **零软失败门禁**：所有 CI 工作流严禁使用 `|| true` 吞掉命令退出码。
- **最小必过检查**（作用域 `scripts/` 与 `tests/`）：
  - `ruff check scripts tests`
  - `pyright scripts tests`
  - `pytest tests/`
- **边界与依赖克制**：脚本保持纯 Python 标准库运行时依赖；若后续引入跨边界复杂 JSON Schema，优先使用 `pydantic v2` 校验，不引入不必要的胶水扩展。
- **变更验证**：修改 `scripts/` 或 `tests/` 后必须通过上述三项门禁，且不得破坏日报生成逻辑与输出格式。
<!-- END GUARDRAILS:v1 -->

## 仓库专属硬规

- **默认分支与提交**：默认分支为 `master`；使用英文 Conventional Commits，提交信息末尾禁止添加 `Co-Authored-By`。
- **保护活跃日报工作流**：未经明确要求，不得改动 `.github/workflows/ai-agent-radar.yml` 的定时调度、权限边界与日报输出格式。
- **保护历史产出数据**：不得手动编辑由 GitHub Actions 自动生成的 `data/` 与 `reports/` 目录内容。
- **离线验证命令**：
  ```bash
  python -m unittest discover -s tests -v
  python scripts/ai_agent_radar.py --config config.json --fixture tests/fixture_repositories.json --dry-run
  ```
- **CI 配置文件**：规则配置见 `pyproject.toml`，PR / `master` 门禁工作流见 `.github/workflows/ci-guardrails.yml`。
