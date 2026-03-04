# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

DrowningYu (溺水鱼) is an **Adobe After Effects ScriptUI Panel plugin** (v0.10.0) written in ExtendScript (`.jsx`). It provides utility tools for motion graphics artists. See `README.md` for the feature list.

### Architecture

- **Entry point**: `DrowningYu.jsx` — includes all sub-modules via `#include` and builds the ScriptUI panel.
- **Sub-modules**: Each feature lives in `DrowningYu/<feature>/` (e.g. `loopYu`, `swayYu`, `lyricYu`, `normalYu`, etc.).
- **Shared utilities**: `DrowningYu/utils.jsx` — settings I/O, helper functions, quaternion math, encoding.
- **Python spider**: `DrowningYu/lyricYu/spider163/` — web scraper for NetEase Cloud Music lyrics. This is the **only component runnable outside Adobe After Effects**.

### Running & testing

- **ExtendScript (`.jsx`)**: Cannot be run or tested in a cloud VM. Requires Adobe After Effects installed on a Windows/macOS machine. Install by copying `DrowningYu.jsx` + `DrowningYu/` folder into `Adobe After Effects 202X/Support Files/Scripts/ScriptUI Panels/`.
- **Python lyrics spider**: Runnable standalone. Requires `requests`, `beautifulsoup4`, `lxml`. Test with:
  ```
  cd DrowningYu/lyricYu/spider163
  python3 -c "import json, requests; from utils import headers; r = requests.get('http://music.163.com/api/song/lyric?id=1853850798&lv=-1&kv=-1&tv=-1', headers=headers); print(json.loads(r.content.decode())['lrc']['lyric'][:200])"
  ```
- **No linter, no automated tests, no build system** — this project has none of these configured.

### Key caveats

- The `.jsx` files are **ExtendScript**, not React JSX. They use Adobe-specific APIs (`app.project`, `CompItem`, `$.fileName`, `system.callSystem`, etc.) and will not parse correctly with standard JavaScript/TypeScript tooling.
- `DrowningYu/lyricYu/spider163/utils.py` has Windows-specific path translation (`/d/path` → `d:\path`). The path functions will not work correctly on Linux, but the HTTP scraping logic is cross-platform.
- `DrowningYu/lyricYu/spider163/dao.py` requires a MySQL database and is not used by default (commented out in `album.py`).
- `DrowningYu/settings.json` stores user preferences and is read/written at runtime by the AE scripts.
