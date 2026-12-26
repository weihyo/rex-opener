<h1 align="center">rex-opener</h1>

<p align="center">
<img src="https://img.shields.io/badge/platform-macOS-lightgrey" alt="macOS">
<a href="https://github.com/weihyo/rex-opener/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License"></a>
</p>

<p align="center">Lightweight macOS Launch Services bridge that routes <code>Cmd+Click</code> <code>file://</code> links from <a href="https://www.superlogical.com/rex">Rex</a> to your own opener script.</p>

Opens triggered from any other app (such as Finder) are transparently forwarded back to their original macOS default applications.

## How it works

Rex delegates `Cmd+Click` on `file://` links directly to macOS Launch Services. `RexOpener.app` runs as a background-only (`LSBackgroundOnly = true`) handler:

1. **Before registering**, `--register` records each file type's existing default app in `~/Library/Application Support/rex-opener/original-handlers.json`.
2. **When triggered**, it checks `NSWorkspace.shared.frontmostApplication?.bundleIdentifier`:
   - If the frontmost app is **Rex** (`com.superlogical.rex`), it invokes the configured `command` with the clicked path (converting `#L42` / `#L42C5` fragments into `path:42` / `path:42:5`).
   - Otherwise, it forwards the file to the saved original default app.

## Installation

Requires macOS with Xcode Command Line Tools (`swiftc`).

```sh
./build.sh
```

This builds `build/RexOpener.app`, ad-hoc signs it, and installs it to `~/Applications/RexOpener.app` (override with `REX_OPENER_INSTALL_DIR`).

## Configuration

Create `${XDG_CONFIG_HOME:-~/.config}/rex-opener/config.json`:

```json
{
  "rexBundleID": "com.superlogical.rex",
  "command": ["/path/to/your/opener", "argument"],
  "env": {},
  "logEnabled": true
}
```

`RexOpener` appends the target path (or `path:line[:col]`) as the final argument to `command`.

## Usage

```sh
# Bind .md and .py to RexOpener (saving original handlers first)
~/Applications/RexOpener.app/Contents/MacOS/RexOpener --register md py

# Restore all original macOS default handlers
~/Applications/RexOpener.app/Contents/MacOS/RexOpener --unregister
```

Logs are written to `~/Library/Application Support/rex-opener/rex-opener.log`.

## License

MIT — see [LICENSE](LICENSE).
