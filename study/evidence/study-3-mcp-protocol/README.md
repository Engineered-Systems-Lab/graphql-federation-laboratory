# Study 3 MCP protocol revision

A check made after study 3's scored run `study3-scored-1`, with the run's pins: which revision of the MCP protocol the study 3 harness, as an MCP client, and its MCP servers agree on, and whether they agree on it through `server/discover` or through `initialize`. It is not a log from the scored run. The run recorded the MCP software (`mcp` 2.3.0 in the [run manifest](../study-3/manifest.json)'s `sdkVersions`) and the transport (streamable HTTP on loopback), but no session log and no protocol revision; the servers' call log records tool calls only ([the call log](../../mcp/README.md#the-call-log)). The Job `study3_mcp_protocol` made this check.

## Result

All four server processes of the run and the harness's client agree on revision **2026-07-28**, through **`server/discover`**. On each of the four, the client sent one `server/discover` request with the header `MCP-Protocol-Version: 2026-07-28` and got status 200, and the session was open; it then sent `tools/list` at the same revision. No `initialize` request was sent. The client's `protocol_version` read `2026-07-28` after each session opened. The `Client` class's default `mode` is `auto`, and `study/harness/mcp_client.py` passes none.

## When and what

- **When:** 2026-11-30, from 06:25:38 to 06:25:45 UTC (by `date -u` on the machine, printed by the run script below).
- **Code:** main at `fc564228f4aeb95f5f5ae9c815a5498c4aa1a5cf`. `git diff 37124bdb3767d8f244e14c3c28832006a7e5b3ea fc564228f4aeb95f5f5ae9c815a5498c4aa1a5cf -- study/mcp study/harness` is empty, so the servers and the client are the code of the run's commit `37124bdb3767d8f244e14c3c28832006a7e5b3ea`.
- **The servers:** the four processes that study 3's five arms ran (`study/launch/make_config.py`, `mcp_server`), with the run's arguments: `raw_server.py --mapping-dir <lab>/federation/mapping-releases` (Alpha and Beta, port 8191), `adapters_server.py` (Gamma, port 8192), `graph_server.py --router-url http://127.0.0.1:8170/ --name graph-apollo --port 8193` (Delta) and `graph_server.py --router-url http://127.0.0.1:8171/graphql --name graph-cosmo --port 8194` (Epsilon). They ran on loopback with no stack, no router and no legacy service running, because only a tool call reaches those, and none was made. One setting differs from the run: `LAB_RESULTS_DIR` named a new scratch folder for the four server processes, the lead developer's choice, so that the call log's folder, which each server makes when it starts, was not made in the machine's results folder. The scratch folder got an empty `mcp-calls` folder and no call log file, because no tool was called.
- **The client:** a probe written for this check, below, run with the harness environment. It opens one session to each server with the same call as `study/harness/mcp_client.py` lines 55 to 59: `create_mcp_http_client` with the `X-Study-Run-Id` header, then `Client(streamable_http_client(url, http_client=http), read_timeout_seconds=...)` with no `mode`. It adds an HTTP event hook to that client which prints each request's JSON-RPC method and `MCP-Protocol-Version` header and each response's status and `MCP-Protocol-Version` header. It lists the tools and calls none.
- **Not done:** no tool call, no model or vendor call, no API key, no task, no scoring, no stack, no Docker and no download. The run bundles and the machine's results folder were not read.
- **Afterwards:** the run script stopped the four servers; nothing listened on ports 8191 to 8194 afterwards, and no Python process was left.

## The environments

These are the existing environments on the machine, used unchanged, and unchanged since before the run: their packages were installed on 2026-10-28 (`study-mcp`) and 2026-11-03 (`study-harness`) UTC, no file or folder in them is newer than the run ([the file-date check](#the-commands)), and they hold exactly the run manifest's SDK versions. The lead developer stated on 2026-11-30 that no environment or system was changed between the run and this check. The run's records do not name the interpreters: the run manifest redacts their paths as `<path>/python.exe`.

| Role | Interpreter | Python | `pip freeze` lines |
| --- | --- | --- | --- |
| The servers (`STUDY_MCP_PYTHON`) | `C:\esl\_venvs\study-mcp\Scripts\python.exe` | 3.14.8 | `mcp==2.3.0`, `mcp-types==2.3.0` (`anthropic` and `openai` are not installed) |
| The client | `C:\esl\_venvs\study-harness\Scripts\python.exe` | 3.14.8 | `anthropic==1.16.0`, `mcp==2.3.0`, `mcp-types==2.3.0`, `openai==3.35.1` |

The run manifest names `anthropic` 1.16.0, `mcp` 2.3.0 and `openai` 3.35.1 on Python 3.14.8. The installed `mcp-types` 2.3.0 lists five protocol revisions: 2024-11-05, 2025-03-26, 2025-06-18 and 2025-11-25 through the `initialize` handshake, and 2026-07-28 through `server/discover`.

## The commands

The checks before the run, from the lab's root in Git Bash:

```sh
git diff 37124bdb3767d8f244e14c3c28832006a7e5b3ea fc564228f4aeb95f5f5ae9c815a5498c4aa1a5cf -- study/mcp study/harness
C:/esl/_venvs/study-mcp/Scripts/python.exe --version
C:/esl/_venvs/study-mcp/Scripts/python.exe -m pip freeze
C:/esl/_venvs/study-harness/Scripts/python.exe --version
C:/esl/_venvs/study-harness/Scripts/python.exe -m pip freeze
```

The file-date check, read only, made later on 2026-11-30 by the Job `study3_mcp_protocol_envs`, from `C:/esl/_venvs` in Git Bash. In this check the time compared with is the scored run's: the run manifest's `createdAt`, 2026-11-24T18:00:23Z, which the commands' output calls "the run" or "the scored run". The first command lists the files newer than the scored run other than `.pyc` caches, counts both kinds and lists the newest `*.dist-info` folders; the second counts the `*.dist-info` folders per day; the third lists and counts the folders newer than the scored run and gives the dates of each environment's own folder, of its `Lib/site-packages` and of its newest folders, because a package removed after the scored run would leave no file behind but a newer folder. The commands, written here on several lines:

```sh
date -u '+%Y-%m-%dT%H:%M:%SZ'
for e in study-mcp study-harness; do
  echo "== $e"
  echo "newer than the run, not .pyc:"
  TZ=UTC find "$e" -type f -newermt '2026-11-24 18:00:23 UTC' ! -name '*.pyc' -printf '%TY-%Tm-%Td %TH:%TM %p\n'
  echo "count: $(find "$e" -type f -newermt '2026-11-24 18:00:23 UTC' ! -name '*.pyc' | wc -l)"
  echo ".pyc newer than the run: $(find "$e" -type f -newermt '2026-11-24 18:00:23 UTC' -name '*.pyc' | wc -l)"
  echo "newest *.dist-info folders:"
  TZ=UTC find "$e" -type d -name '*.dist-info' -printf '%TY-%Tm-%Td %TH:%TM %p\n' | sort -r | head -n 3
done
date -u '+%Y-%m-%dT%H:%M:%SZ'

date -u '+%Y-%m-%dT%H:%M:%SZ'
for e in study-mcp study-harness; do
  echo "== $e: *.dist-info folders per day (UTC)"
  TZ=UTC find "$e" -type d -name '*.dist-info' -printf '%TY-%Tm-%Td\n' | sort | uniq -c
done
date -u '+%Y-%m-%dT%H:%M:%SZ'

date -u '+%Y-%m-%dT%H:%M:%SZ'
for e in study-mcp study-harness; do
  echo "== $e: folders"
  echo "folders newer than the scored run:"
  TZ=UTC find "$e" -type d -newermt '2026-11-24 18:00:23 UTC' -printf '%TY-%Tm-%Td %TH:%TM %p\n'
  echo "count: $(find "$e" -type d -newermt '2026-11-24 18:00:23 UTC' | wc -l)"
  echo "site-packages and the environment's own folder:"
  TZ=UTC find "$e" "$e/Lib/site-packages" -maxdepth 0 -printf '%TY-%Tm-%Td %TH:%TM %p\n'
  echo "newest folders:"
  TZ=UTC find "$e" -type d -printf '%TY-%Tm-%Td %TH:%TM %p\n' | sort -r | head -n 3
done
date -u '+%Y-%m-%dT%H:%M:%SZ'
```

Their output:

```text
2026-11-30T17:55:58Z
== study-mcp
newer than the run, not .pyc:
count: 0
.pyc newer than the run: 0
newest *.dist-info folders:
2026-10-28 20:30 study-mcp/Lib/site-packages/statsmodels-0.15.0.dist-info
2026-10-28 20:30 study-mcp/Lib/site-packages/starlette-1.9.0.dist-info
2026-10-28 20:30 study-mcp/Lib/site-packages/sse_starlette-3.5.0.dist-info
== study-harness
newer than the run, not .pyc:
count: 0
.pyc newer than the run: 0
newest *.dist-info folders:
2026-11-03 00:22 study-harness/Lib/site-packages/mcp-2.3.0.dist-info
2026-11-03 00:22 study-harness/Lib/site-packages/anthropic-1.16.0.dist-info
2026-11-03 00:21 study-harness/Lib/site-packages/uvicorn-0.54.0.dist-info
2026-11-30T17:59:00Z

2026-11-30T18:18:51Z
== study-mcp: *.dist-info folders per day (UTC)
     43 2026-10-28
== study-harness: *.dist-info folders per day (UTC)
     35 2026-11-03
2026-11-30T18:18:53Z

2026-11-30T18:34:01Z
== study-mcp: folders
folders newer than the scored run:
count: 0
site-packages and the environment's own folder:
2026-10-28 20:29 study-mcp
2026-10-28 20:30 study-mcp/Lib/site-packages
newest folders:
2026-10-28 20:30 study-mcp/Scripts
2026-10-28 20:30 study-mcp/Lib/site-packages/statsmodels/tsa/vector_ar/tests/results/__pycache__
2026-10-28 20:30 study-mcp/Lib/site-packages/statsmodels/tsa/vector_ar/tests/results
== study-harness: folders
folders newer than the scored run:
count: 0
site-packages and the environment's own folder:
2026-11-03 00:04 study-harness
2026-11-03 00:22 study-harness/Lib/site-packages
newest folders:
2026-11-03 00:22 study-harness/Scripts
2026-11-03 00:22 study-harness/Lib/site-packages/mcp/types/__pycache__
2026-11-03 00:22 study-harness/Lib/site-packages/mcp/types
2026-11-30T18:34:05Z
```

The run script, `bash run_probe.sh > probe-output.txt 2>&1`, run from Git Bash. Its scratch folder, outside the repository, is written `<scratch>` here:

```sh
#!/usr/bin/env bash
# Starts the four study 3 MCP server processes with the run's argv, runs the probe, stops the servers.
S='<scratch>'
LAB='C:/esl/graphql-federation-laboratory'
MCPPY='C:/esl/_venvs/study-mcp/Scripts/python.exe'
HARNESSPY='C:/esl/_venvs/study-harness/Scripts/python.exe'
cd "$S/run" || exit 1
export LAB_RESULTS_DIR="$S/results"
echo "start: $(date -u '+%Y-%m-%dT%H:%M:%SZ')"
"$MCPPY" -B "$LAB/study/mcp/raw_server.py" --mapping-dir "$LAB/federation/mapping-releases" > raw.out 2>&1 & P1=$!
"$MCPPY" -B "$LAB/study/mcp/adapters_server.py" > adapters.out 2>&1 & P2=$!
"$MCPPY" -B "$LAB/study/mcp/graph_server.py" --router-url http://127.0.0.1:8170/ --name graph-apollo --port 8193 > apollo.out 2>&1 & P3=$!
"$MCPPY" -B "$LAB/study/mcp/graph_server.py" --router-url http://127.0.0.1:8171/graphql --name graph-cosmo --port 8194 > cosmo.out 2>&1 & P4=$!
for i in $(seq 1 60); do
  n=$(netstat -ano | grep -cE "127.0.0.1:819[1-4] .*LISTENING")
  [ "$n" -ge 4 ] && break
  sleep 0.5
done
echo "listening: $n of 4"
"$HARNESSPY" -B -I "$S/probe/probe_mcp_protocol.py" http://127.0.0.1:8191/mcp http://127.0.0.1:8192/mcp http://127.0.0.1:8193/mcp http://127.0.0.1:8194/mcp
echo "probe exit: $?"
kill $P1 $P2 $P3 $P4
wait $P1 $P2 $P3 $P4 2>/dev/null
sleep 1
echo "still listening after stop: $(netstat -ano | grep -cE '127.0.0.1:819[1-4] .*LISTENING')"
echo "end: $(date -u '+%Y-%m-%dT%H:%M:%SZ')"
```

The probe, `probe_mcp_protocol.py`, verbatim:

```python
"""Probe for Job study3_mcp_protocol: which MCP protocol revision the study 3 harness client and servers agree on, and how.

Opens one session to each server URL given on the command line with the same call as study/harness/mcp_client.py lines 55 to 59
(create_mcp_http_client with the X-Study-Run-Id header, then Client(streamable_http_client(url, http_client=http),
read_timeout_seconds=...), no mode), with an HTTP event hook added to the client that prints each request's JSON-RPC method and
MCP-Protocol-Version header and each response's status and MCP-Protocol-Version header. It lists the tools and calls none.
"""
import asyncio
import json
import sys
from importlib.metadata import version

RUN_ID_HEADER = 'X-Study-Run-Id'


async def probe(url):
    from mcp import Client
    from mcp.client.streamable_http import create_mcp_http_client, streamable_http_client
    events = []

    async def on_request(request):
        try:
            body = json.loads(request.content or b'null')
        except ValueError:
            body = None
        method = body.get('method') if isinstance(body, dict) else None
        events.append(('request', request.method, method, request.headers.get('mcp-protocol-version')))

    async def on_response(response):
        events.append(('response', response.status_code, response.headers.get('mcp-protocol-version')))

    http = create_mcp_http_client(headers={RUN_ID_HEADER: 'probe-study3-mcp-protocol'})
    http.event_hooks = {'request': [on_request], 'response': [on_response]}
    async with http:
        async with Client(streamable_http_client(url, http_client=http), read_timeout_seconds=120.0) as client:
            agreed = client.protocol_version
            opened = [e for e in events if e[0] == 'request']
            tools = [t.name for t in (await client.list_tools()).tools]
    print('URL', url)
    for event in events:
        print('  ', *event)
    print('  agreed revision:', agreed)
    print('  methods before the session opened:', [e[2] for e in opened])
    print('  opened through:', 'server/discover' if 'server/discover' in [e[2] for e in opened] and 'initialize' not in [e[2] for e in opened]
          else 'initialize' if 'initialize' in [e[2] for e in opened] else 'neither')
    print('  tools listed (none called):', tools)


def main():
    print('python', sys.version.split()[0], '| mcp', version('mcp'), '| mcp-types', version('mcp-types'))
    from mcp import Client
    print('Client mode default:', Client.__dataclass_fields__['mode'].default if hasattr(Client, '__dataclass_fields__') else 'n/a')
    for url in sys.argv[1:]:
        asyncio.run(probe(url))


if __name__ == '__main__':
    main()
```

## The raw output

`probe-output.txt`, everything the run script printed, the probe's lines included:

```text
start: 2026-11-30T06:25:38Z
listening: 4 of 4
python 3.14.8 | mcp 2.3.0 | mcp-types 2.3.0
Client mode default: auto
URL http://127.0.0.1:8191/mcp
   request POST server/discover 2026-07-28
   response 200 None
   request POST tools/list 2026-07-28
   response 200 None
  agreed revision: 2026-07-28
  methods before the session opened: ['server/discover']
  opened through: server/discover
  tools listed (none called): ['http_request', 'soap_request', 'read_mapping_release']
URL http://127.0.0.1:8192/mcp
   request POST server/discover 2026-07-28
   response 200 None
   request POST tools/list 2026-07-28
   response 200 None
  agreed revision: 2026-07-28
  methods before the session opened: ['server/discover']
  opened through: server/discover
  tools listed (none called): ['graphql_query']
URL http://127.0.0.1:8193/mcp
   request POST server/discover 2026-07-28
   response 200 None
   request POST tools/list 2026-07-28
   response 200 None
  agreed revision: 2026-07-28
  methods before the session opened: ['server/discover']
  opened through: server/discover
  tools listed (none called): ['graphql_query']
URL http://127.0.0.1:8194/mcp
   request POST server/discover 2026-07-28
   response 200 None
   request POST tools/list 2026-07-28
   response 200 None
  agreed revision: 2026-07-28
  methods before the session opened: ['server/discover']
  opened through: server/discover
  tools listed (none called): ['graphql_query']
probe exit: 0
still listening after stop: 0
end: 2026-11-30T06:25:45Z
```

What each server printed (its standard output and error, one file each):

`raw.out` (raw_server.py, port 8191):

```text
INFO:     Started server process [40020]
INFO:     Waiting for application startup.
StreamableHTTP session manager started
INFO:     Application startup complete.
INFO:     Uvicorn running on http://127.0.0.1:8191 (Press CTRL+C to quit)
INFO:     127.0.0.1:64314 - "POST /mcp HTTP/1.1" 200 OK
INFO:     127.0.0.1:64314 - "POST /mcp HTTP/1.1" 200 OK
```

`adapters.out` (adapters_server.py, port 8192):

```text
INFO:     Started server process [51476]
INFO:     Waiting for application startup.
StreamableHTTP session manager started
INFO:     Application startup complete.
INFO:     Uvicorn running on http://127.0.0.1:8192 (Press CTRL+C to quit)
INFO:     127.0.0.1:64319 - "POST /mcp HTTP/1.1" 200 OK
INFO:     127.0.0.1:64319 - "POST /mcp HTTP/1.1" 200 OK
```

`apollo.out` (graph_server.py graph-apollo, port 8193):

```text
INFO:     Started server process [2232]
INFO:     Waiting for application startup.
StreamableHTTP session manager started
INFO:     Application startup complete.
INFO:     Uvicorn running on http://127.0.0.1:8193 (Press CTRL+C to quit)
INFO:     127.0.0.1:64322 - "POST /mcp HTTP/1.1" 200 OK
INFO:     127.0.0.1:64322 - "POST /mcp HTTP/1.1" 200 OK
```

`cosmo.out` (graph_server.py graph-cosmo, port 8194):

```text
INFO:     Started server process [52032]
INFO:     Waiting for application startup.
StreamableHTTP session manager started
INFO:     Application startup complete.
INFO:     Uvicorn running on http://127.0.0.1:8194 (Press CTRL+C to quit)
INFO:     127.0.0.1:64326 - "POST /mcp HTTP/1.1" 200 OK
INFO:     127.0.0.1:64326 - "POST /mcp HTTP/1.1" 200 OK
```

## Checksums

`SHA256SUMS` holds the SHA-256 of `README.md` as committed (LF line ends) and of the probe's files as they were written: `probe_mcp_protocol.py` with LF line ends, and the output files with the line ends the processes wrote (CRLF for Python's and the servers' lines, LF for the run script's own lines). This README shows them with LF line ends. The run script holds the scratch folder's path, which is not shown, so it has no checksum here. The files stay outside the repository.
