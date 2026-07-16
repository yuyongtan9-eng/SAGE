# Honor USER_MODEL_NAME Environment Override

## Problem

`run_all_scenarios.sh` documents and exports `USER_MODEL_NAME`, but `config/user_agent_config.py` assigns a fixed model name. As a result, callers cannot select a user model through the advertised environment variable.

## Design

Read `USER_MODEL_NAME` with `os.environ.get`, preserving `Qwen/Qwen3.5-397B-A17B` as the fallback when the variable is unset.

Add a focused regression test that imports the configuration in isolated subprocesses:

- without `USER_MODEL_NAME`, the existing default remains unchanged;
- with `USER_MODEL_NAME` set, the configured value matches the override.

Using subprocesses avoids module-import caching and verifies the behavior users exercise.

## Scope

Only the user-model configuration and its regression test change. No other model settings, shell scripts, or analysis documentation are modified.
