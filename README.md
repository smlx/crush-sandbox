# Crush Sandbox

An ephemeral [systemd-run](https://www.freedesktop.org/software/systemd/man/latest/systemd-run.html) sandbox for [crush](https://github.com/charmbracelet/crush) on Linux workstations. It restricts `crush` to protect your system from unintended agentic modifications. 🙈

## Features

- Run `crush` (or `claude`) in a `systemd-run --user` sandbox that isolates the filesystem, `/run/user/$UID` sockets, PID visibility, and baseline resources (`TasksMax=256`, `MemoryMax=8G`, `UMask=0077`).
- Masks `/run/user/$UID` with a read-only `tmpfs` and hides `/run/docker.sock` and `/run/podman`, exposing only a filtered `xdg-dbus-proxy` socket (for desktop notifications) and a validated `SSH_AUTH_SOCK` (when set to an existing socket).
- Keeps CLI policy directories read-only (`~/.config/crush`, `~/.config/git`, and `~/.config/claude/{settings.json,hooks,commands,agents}`) while allowing writes to the project directory, mutable CLI state, `~/.cache`, and optional `~/.ansible` / `~/go` directories.
- Support API keys from various providers either predefined in an environment variable or dynamically loaded from a password manager.
- Mount additional paths as arguments to provide read-only access to other directories (validated with `realpath -e` and blocked for sensitive host directories like `~/.ssh`, `~/.gnupg`, `~/.aws`, and `~/.config/systemd`).
- Filters inherited `systemd --user` environment variables with `PassEnvironment` and `UnsetEnvironment`.

## Prerequisites

Ensure `systemd` is in use, and `xdg-dbus-proxy` is installed.

## Installation

1. Install the upstream `crush` binary to `/usr/local/libexec/crush`.
1. Install the user service template:

   ```bash
   mkdir -p ~/.config/systemd/user
   cp crush-proxy@.service ~/.config/systemd/user/
   systemctl --user daemon-reload
   ```

1. Place the wrapper script in your `$PATH` and make it executable:

   ```bash
   cp crush ~/.local/bin/
   chmod +x /usr/local/bin/crush
   ```

## Usage

1. Run `crush`.
2. Configure the launch environment using the interactive prompt.
3. Launch crush.

## Dynamic loading of credentials

Crush supports OAuth2, so you can get a token dynamically from within crush for many providers.

Two that don't support OAuth2:

1. Gemini API: needs an API key.
1. GitHub MCP: needs a PAT.

Those are supported by defining a function `crush_api_key_command_xxxx` or a function `github_pat_command_xxxx` that returns the token as a string.
The `xxxx` can be any string: the script dynamically loads any function matching this pattern and sets either `XXXX_API_KEY` or `GITHUB_PAT` respectively.

These can then be added via `crushrc`:

```bash
provider add gemini --api-key "$GEMINI_API_KEY"

mcp add github \
	--type http \
	--header Authorization "Bearer $GITHUB_PAT" \
	--url "https://api.githubcopilot.com/mcp/"
```

## Gotchas & Limitations

- Execution in `/`, `$HOME`, or broad parent directories (e.g. `~/dev`, `~/src`, `~/projects`, `~/work`, `~/code`) is blocked to prevent sensitive data exposure. Optionally set `SANDBOX_ALLOWED_ROOTS` (colon-separated) to enforce an explicit workspace allowlist.
- Paths containing whitespace or `:` are rejected because `systemd` `BindPaths=` / `BindReadOnlyPaths=` use them as delimiters.
- `SSH_AUTH_SOCK` is forwarded by default when set to a valid Unix socket, omitted cleanly when unset or empty, and rejected (fail closed) if set to an invalid path.
- Debug logging in `crush` is opt-in: set `CRUSH_SANDBOX_DEBUG=1` or pass `-- --debug`.
- Neovim (`~/.config/nvim`, `~/.local/{share,state}/nvim`) and Docker (`~/.docker`, `/run/docker.sock`) are not mounted into the sandbox.
- On `systemd` 258+, `PrivatePIDs=yes` is enabled automatically alongside `ProtectProc=invisible` and `ProcSubset=pid`.
