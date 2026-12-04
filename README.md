# Houdini MCP marketplace

[HoudiniMCP](https://github.com/JuyeongYi/HoudiniMCP) 를 Claude Code 에서 쓰기 위한 플러그인 마켓플레이스다.
MCP 서버 연결과 서브에이전트를 담는다. 툴 자체(MCP 서버와 Houdini 패키지)는 HoudiniMCP 저장소에 있다.

**Houdini 툴을 가르치는 스킬은 여기에 없다.** MCP 서버가 Skills 확장(`io.modelcontextprotocol/skills`)으로 직접
제공하므로, 서버에 연결하면 Claude Code(2.1.331 이상)에 뜬다. 원본은 HoudiniMCP 저장소의 팩 안에 있다.
MCP 스킬을 지원하지 않는 클라이언트는 서버의 `get_entries` 가 알려 주는 URI 를 리소스로 읽는다.

English: [README.en.md](README.en.md)

## 설치

```text
/plugin marketplace add JuyeongYi/houdini_mcp_marketplace
/plugin install houdini-mcp@houdini-mcp
/plugin install houdini-mcp-dop@houdini-mcp
```

- 팩 플러그인은 `houdini-mcp` 와 `houdini-mcp-base` 에 의존하므로 함께 설치된다.
- 플러그인에는 툴이 없다. 툴과 스킬은 Houdini 세션에 HoudiniMCP 패키지가 로드돼 있어야 나온다.
  설치는 HoudiniMCP 의 README 를 따른다.
- `houdini-mcp` 가 MCP 서버 연결(`plugins/houdini-mcp/.mcp.json`, `http://127.0.0.1:<port>/mcp`)을
  선언한다. 포트는 플러그인 옵션(기본 `22926`, 서버의 `HOUDINI_MCP_PORT`). 프로젝트 `.mcp.json` 이
  같은 서버를 연결하고 있으면 툴이 두 접두사로 두 번 보이니 한쪽만 쓴다.

갱신:

```text
/plugin marketplace update houdini-mcp
/plugin update houdini-mcp-dop@houdini-mcp
```

설치된 사본은 `plugin.json` 의 `version` 이 바뀔 때만 갱신된다. **에이전트를 고치면 그
플러그인의 `version` 을 올린다.**

스킬만 담던 플러그인(sop, vex, mat, lop, hda, rig, chop, io, cop, top, groom)은 카탈로그에서 뺐다. 설치해 두었다면
`/plugin uninstall houdini-mcp-sop@houdini-mcp` 처럼 지운다.

`khouwledge` 플러그인도 카탈로그에서 뺐다. 자체 마켓플레이스
[khouwledge-plugin](https://github.com/JuyeongYi/khouwledge-plugin) 에서 설치한다:

```text
/plugin uninstall khouwledge@houdini-mcp
/plugin marketplace add JuyeongYi/khouwledge-plugin
/plugin install khouwledge@khouwledge
```

## 플러그인

```
plugins/<플러그인>/
  .claude-plugin/plugin.json     매니페스트 (이름 houdini-mcp-<도메인>)
  agents/<에이전트>.md            서브에이전트 (필요한 곳만)
```

| 플러그인 | HoudiniMCP 팩 | 담는 것 |
|---|---|---|
| `houdini-mcp` | `houdini_mcp` | MCP 서버 연결 |
| `houdini-mcp-base` | `houdini_mcp_base` | 서브에이전트 `houdini-scene-auditor` |
| `houdini-mcp-render` | `houdini_mcp_render` | 서브에이전트 `render-qc` |
| `houdini-mcp-dop` | `houdini_mcp_dop` | 서브에이전트 `simulation-debugger` |
| `houdini-mcp-dop-rbd` | `houdini_mcp_dop_rbd` | 서브에이전트 `rbd-diagnostician` |

## 툴과 어긋나지 않게

저장소가 둘이라 툴 개명을 서브에이전트가 따라가지 못해도 아무것도 깨지지 않는다. 그래서
`scripts/check_tools.py` 가 그 이음새를 검사한다: HoudiniMCP 소스에서 툴·인자 이름을 읽어(그쪽의
`scripts/gen_pack_readmes.py`, Houdini 불필요) 에이전트가 백틱으로 적은 snake_case 식별자가
전부 존재하는지 본다. 툴도 인자도 아닌 이름(예시로 든 노드 이름 등)은
`scripts/tool_check_allowlist.txt` 에 적는다.

```text
python scripts/check_tools.py                    # ../HoudiniMCP 를 읽는다
python scripts/check_tools.py --mcp-repo <경로>
claude plugin validate . --strict                # 마켓플레이스
claude plugin validate plugins/houdini-mcp-dop --strict
```

에이전트를 고치거나 HoudiniMCP 에서 툴을 바꾼 뒤에는 둘 다 돌린다. 스킬은 HoudiniMCP 의
`tests/core/test_skills.py` 가 검사한다.

## 작성 규칙

- 플러그인 내용은 영어로 쓴다.
- 에이전트에는 Houdini 에서 실측한 것이나 툴이 스스로 말하는 것만 적는다. 툴 목록과 인자는 HoudiniMCP 의
  팩별 `README.md`(생성물)에 있으니 나열하지 않는다.
- 툴 이름은 접두사 없이 맨 이름으로 적는다(`make_video`). 접두사는 서버를 어떻게 연결했는지에 따라 다르다.
- 서브에이전트 프론트매터: `tools` 는 Read/Grep/Glob, `ToolSearch`(지연 로딩된 MCP 툴을 불러온다)와 Houdini 서버 툴만 연다. 서버 접두사는 플러그인 연결
  (`mcp__plugin_houdini-mcp_houdini__*`)과 프로젝트 `.mcp.json` 의 `houdini` 키(`mcp__houdini__*`) 두 가지를 적는다.
  서버 키를 다르게 붙였다면 에이전트가 툴을 못 본다. `run_python` 은 `disallowedTools` 로 막고, `model`·`effort` 는
  일의 성격에 맞춰 명시한다(기계적 점검은 sonnet, 원인 진단은 opus).
