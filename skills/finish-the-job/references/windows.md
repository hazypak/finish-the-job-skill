# Windows tooling traps

| Symptom | Cause | Fix |
|---|---|---|
| Accented letters and symbols turn to garbage | PowerShell 5.1 `Get-Content`/`Set-Content` change the encoding | Edit with the editor tool, or Python with `encoding='utf-8'` and `newline='\n'` |
| Shell heredoc breaks on JavaScript | Backticks and quotes | Write a script file, or a quoted heredoc (`<<'PY'`) with `assert old in text` before each replace |
| `npx` aborts a PowerShell script | It writes a hint to stderr while errors are set to stop | `cmd /c "npx ... 2>&1"` |
| Git Bash npm shims fail | Space in the project folder name | Run npm and npx from PowerShell |
| `git commit -F -` fails with "pathspec did not match" | PowerShell 5.1 pipes it badly | Write the message to a file, `git commit -F <file>` |
| `/c` becomes `C:/` in a command | Git Bash path conversion | Set `MSYS_NO_PATHCONV=1` first |
| Printing emoji from Python crashes | cp1252 console | `PYTHONIOENCODING=utf-8` |
| Deleting by wildcard removed too much | Pattern matched other apps | Delete explicit folder names, after listing them with sizes |
| Admin step "did nothing" | The permission box opened behind other windows | Check the result yourself instead of asking whether it worked |

## Headless browser screenshots

- WebGL needs `--use-gl=swiftshader --enable-webgl --ignore-gpu-blocklist`.
- Lazy sections exist only after scrolling: wait for an element that is there from the start, scroll, wait, capture.
