## Proxy helpers: activate_proxies / deactivate_proxies for private servers

These shell functions toggle HTTP/HTTPS proxy environment variables for your current shell session. They are intentionally mutually exclusive with the EDA tools environment.

> [!WARNING]
> Do not use proxies and EDA tools at the same time. Purge/unset one before enabling the other.
>
> **THEY ARE MUTUALLY EXCLUSIVE** with the EDA tools.

### Prerequisites

- The functions are loaded in your shell.
- `INSIDE_CONFIGURATION=true` (as in the script) to allow them to take effect.
- Environment Modules is available (`module` command), used only for a safety check.

### Quick start

Activate proxies for this shell:

```bash
activate_proxies
env | grep -i '^http.*proxy' || echo "No HTTP(S) proxy vars set"
```

Deactivate proxies and verify:

```bash
deactivate_proxies
env | grep -i proxy || echo "No proxy vars set"
```

### What the functions do

#### activate_proxies

- If `INSIDE_CONFIGURATION` is true, first checks that no EDA modules are loaded (`module list`). If any are detected, it prints a red warning and returns with exit code 1.
- Exports four variables for HTTP/HTTPS traffic: `http_proxy`, `https_proxy`, `HTTP_PROXY`, `HTTPS_PROXY`.

#### deactivate_proxies

- If `INSIDE_CONFIGURATION` is true, unsets `http_proxy`, `https_proxy`, `HTTP_PROXY`, `HTTPS_PROXY`.

#### Scope and persistence

- Changes apply to the current shell and its child processes only.
- They are not persistent across new terminals. If you add `activate_proxies` to your shell rc, remember it will conflict with EDA tools usage.

### Troubleshooting

- Error: "EDA environment variables are set, UNSET THEM BEFORE USING PROXIES!"
  - Run `deactivate_eda_tools` or `module --force purge`, then retry `activate_proxies`.
- Proxies not taking effect
  - Ensure the script defining the functions was sourced in the same shell and `INSIDE_CONFIGURATION=true`.
  - Check variables: `env | grep -i '^http.*proxy'`.
  - Test with verbose curl: `curl -v http://example.com` and look for a `CONNECT 192.168.42.1:3128` line.
- Different proxy required
  - Override the variables as needed for your proxy.
- Tool-specific settings
  - Some tools (apt, npm, git, conda) may have their own proxy configs that can override or ignore environment variables. Configure them accordingly if needed.

> [!TIP]
> To switch between environments smoothly: `deactivate_proxies` -> `activate_eda_tools`, or `deactivate_eda_tools` -> `activate_proxies`. Keep only one active at a time.
