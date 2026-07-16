# Honor USER_MODEL_NAME Environment Override Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Make the documented `USER_MODEL_NAME` environment variable control the simulated user model while preserving the current default.

**Architecture:** Keep configuration lookup inside `config/user_agent_config.py`. Add a standard-library regression test that imports the configuration in isolated subprocesses with a stubbed `openai` module, so import caching and optional dependency installation cannot hide the behavior.

**Tech Stack:** Python, `unittest`, `subprocess`, environment variables.

## Global Constraints

- Preserve `Qwen/Qwen3.5-397B-A17B` when `USER_MODEL_NAME` is unset.
- Add no runtime or test dependencies.
- Change only the user-model configuration and its focused regression test.

---

### Task 1: Honor the user model environment override

**Files:**
- Create: `tests/test_user_agent_config.py`
- Modify: `config/user_agent_config.py:23`

**Interfaces:**
- Consumes: optional process environment variable `USER_MODEL_NAME: str`.
- Produces: module constant `config.user_agent_config.USER_MODEL_NAME: str`.

- [ ] **Step 1: Write the failing test**

```python
import os
from pathlib import Path
import subprocess
import sys
import unittest


REPO_ROOT = Path(__file__).resolve().parents[1]
READ_MODEL_NAME = """
import sys
import types

openai = types.ModuleType("openai")
openai.OpenAI = object
sys.modules["openai"] = openai

from config.user_agent_config import USER_MODEL_NAME

print(USER_MODEL_NAME)
"""


class UserModelNameConfigTest(unittest.TestCase):
    def read_model_name(self, override=None):
        env = os.environ.copy()
        env.pop("USER_MODEL_NAME", None)
        if override is not None:
            env["USER_MODEL_NAME"] = override

        result = subprocess.run(
            [sys.executable, "-c", READ_MODEL_NAME],
            cwd=REPO_ROOT,
            env=env,
            check=True,
            capture_output=True,
            text=True,
        )
        return result.stdout.strip()

    def test_uses_existing_default_when_environment_is_unset(self):
        self.assertEqual(
            self.read_model_name(),
            "Qwen/Qwen3.5-397B-A17B",
        )

    def test_uses_user_model_name_from_environment(self):
        self.assertEqual(
            self.read_model_name("example/custom-model"),
            "example/custom-model",
        )


if __name__ == "__main__":
    unittest.main()
```

- [ ] **Step 2: Run the test to verify it fails**

Run: `python -m unittest discover -s tests -p "test_user_agent_config.py" -v`

Expected: the default test passes and the environment-override test fails because the module returns `Qwen/Qwen3.5-397B-A17B`.

- [ ] **Step 3: Write the minimal implementation**

Replace the hard-coded assignment with:

```python
USER_MODEL_NAME = os.environ.get(
    "USER_MODEL_NAME",
    "Qwen/Qwen3.5-397B-A17B",
)
```

- [ ] **Step 4: Run focused verification**

Run: `python -m unittest discover -s tests -p "test_user_agent_config.py" -v`

Expected: two tests pass.

Run: `python -m py_compile config/user_agent_config.py tests/test_user_agent_config.py`

Expected: command exits successfully with no output.

- [ ] **Step 5: Commit**

```bash
git add tests/test_user_agent_config.py config/user_agent_config.py
git commit -m "fix(config): honor USER_MODEL_NAME environment override"
```
