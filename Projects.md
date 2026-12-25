# Projects

The part Build Projects and Capstones begins with Projects: Find Yours (`#pr-map`). Its finder filters by part, level, time and words in the title or the skills. Two kinds of project follow it. The Field Projects are the part before this one: they start with a question and end in a one-page report. See [Field Projects and iTERMiNAL](Field-Projects-and-iTERMiNAL).

- **Build projects** end in a program you keep: a backup, a game, a DNS server, a search engine, a database, an assistant. Every one has working code, tests and a kit you can download from its page.
- **Capstones** (`#capstone`, `#web-capstone`) pull the Python and the web half of the book together. Where to Go From Here (`#next`) follows them.

| Project | Route | Code and tests |
| --- | --- | --- |
| B01: A Backup You Have Tested | `#pr-backup` | [labs/projects/backup](https://github.com/JUPiTER-JVCK/CODEX_LMS/tree/e23ec1ce468af080a89c72eae2432652f8ddd637/labs/projects/backup) |
| B02: A Game in the Browser | `#pr-game` | [labs/projects/game](https://github.com/JUPiTER-JVCK/CODEX_LMS/tree/e23ec1ce468af080a89c72eae2432652f8ddd637/labs/projects/game) |
| B03: A DNS Server That Says No | `#pr-dns` | [labs/projects/dns](https://github.com/JUPiTER-JVCK/CODEX_LMS/tree/e23ec1ce468af080a89c72eae2432652f8ddd637/labs/projects/dns) |
| B04: A Search Engine for Your Notes | `#pr-search` | [labs/projects/search](https://github.com/JUPiTER-JVCK/CODEX_LMS/tree/e23ec1ce468af080a89c72eae2432652f8ddd637/labs/projects/search) |
| B05: One Question, Real Data | `#pr-climate` | [labs/projects/climate](https://github.com/JUPiTER-JVCK/CODEX_LMS/tree/e23ec1ce468af080a89c72eae2432652f8ddd637/labs/projects/climate) |
| B06: A Database That Survives the Plug | `#pr-kv` | [labs/projects/kv](https://github.com/JUPiTER-JVCK/CODEX_LMS/tree/e23ec1ce468af080a89c72eae2432652f8ddd637/labs/projects/kv) |
| B07: Teach a Page to Read Digits | `#pr-digits` | [labs/projects/digits](https://github.com/JUPiTER-JVCK/CODEX_LMS/tree/e23ec1ce468af080a89c72eae2432652f8ddd637/labs/projects/digits) |
| B08: An Assistant on a Leash | `#pr-agent` | [labs/projects/agent](https://github.com/JUPiTER-JVCK/CODEX_LMS/tree/e23ec1ce468af080a89c72eae2432652f8ddd637/labs/projects/agent) |
| B09: Watch Your Own Systems | `#pr-watch` | [labs/projects/watch](https://github.com/JUPiTER-JVCK/CODEX_LMS/tree/e23ec1ce468af080a89c72eae2432652f8ddd637/labs/projects/watch) |
| B10: Two Services That Trust Nobody | `#pr-ca` | [labs/projects/ca](https://github.com/JUPiTER-JVCK/CODEX_LMS/tree/e23ec1ce468af080a89c72eae2432652f8ddd637/labs/projects/ca) |
| B11: A Detective’s Desk | `#pr-siem` | [labs/projects/siem](https://github.com/JUPiTER-JVCK/CODEX_LMS/tree/e23ec1ce468af080a89c72eae2432652f8ddd637/labs/projects/siem) |
| B12: Draw a File | `#pr-poster` | [labs/projects/poster](https://github.com/JUPiTER-JVCK/CODEX_LMS/tree/e23ec1ce468af080a89c72eae2432652f8ddd637/labs/projects/poster) |
| B13: Chat from Scratch | `#pr-chat` | [labs/projects/chat](https://github.com/JUPiTER-JVCK/CODEX_LMS/tree/e23ec1ce468af080a89c72eae2432652f8ddd637/labs/projects/chat) |
| B14: Ship It | `#pr-ship` | [labs/projects/ship](https://github.com/JUPiTER-JVCK/CODEX_LMS/tree/e23ec1ce468af080a89c72eae2432652f8ddd637/labs/projects/ship) |

## Run the tests

```sh
python3 test/projects.py            # all projects, several at a time
python3 test/projects.py kv chat    # only these
```

The tests need nothing but Python 3 and Node, with four exceptions: `backup` needs `restic`, `zsh` and `jq`, `climate` needs `duckdb`, `ca` needs `cryptography`, and the browser checks need Playwright. A test says so and is skipped if a tool is missing.
