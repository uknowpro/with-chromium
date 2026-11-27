# with-chromium

Run a command with a temporary Chrome or Chromium instance. The launcher waits for the Chrome DevTools Protocol (CDP) endpoint, runs your command, and cleans up the browser and its temporary profile on exit.

Use `--attach` to run a command against a browser you already have open.

## Requirements

Linux, Bash 4 or later, and a recent Chrome or Chromium installation. Temporary browser launches use `curl` to check readiness. A desktop session is required for `--visible`.

## Usage

```sh
./with-chromium --check
./with-chromium -- sh -c 'curl -fsS --noproxy "*" "$CHROMIUM_CDP_URL/json/version"'
./with-chromium --visible -- node smoke-test.js
```

Set `CHROMIUM_BIN` to select a specific browser executable. Each launch uses its own loopback port and temporary profile. The launcher returns the command's exit status. `--check` starts the browser, verifies readiness, and exits.

### Use a running browser

1. In Chrome 144 or later, open `chrome://inspect/#remote-debugging` and enable remote debugging.
2. Run a CDP client with `--attach`. When the client connects, approve the connection in Chrome.

```sh
./with-chromium --attach -- node inspect-browser.js
```

Have your client read `CHROMIUM_CDP_WS_URL` and connect to that browser WebSocket. By default the launcher reads Chrome's `DevToolsActivePort` file from the standard Linux Chrome user-data directory. If your browser uses a different directory, set `CHROMIUM_USER_DATA_DIR` to the directory that contains the file. The browser stays open when your command exits. [Chrome's connection guide](https://developer.chrome.com/docs/devtools/agents/get-started/configuration/#connect-to-an-existing-browser-session)

### Environment passed to the command

| Variable | Value |
| --- | --- |
| `CHROMIUM_CDP_PORT` | Local debugging port |
| `CHROMIUM_CDP_WS_URL` | Browser-level WebSocket endpoint |
| `CHROMIUM_CDP_URL` | HTTP discovery endpoint for temporary launches. Empty in `--attach` mode, where Chrome can require WebSocket approval. |

Run commands you trust. A client attached to your existing Chrome can access signed-in tabs and data available to the browser session. Chrome prompts for approval when remote debugging was enabled through `chrome://inspect/#remote-debugging`. Temporary launches keep the default browser sandbox settings.
