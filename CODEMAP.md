# Codemap: homelab

← [README](README.md)

> Generated from commit `7462807` by `scripts/codemap.py`. Regenerate it from the workspace root with `python3 scripts/codemap.py homelab`; don't edit it by hand.

## Files

Each box is a source file and its function count; an arrow means calls into that file.

```mermaid
flowchart LR
    n_install_sh["install.sh · 41"]
    n_containers_core_vaultwarden_post_start_sh["containers/core/vaultwarden/post-start.sh · 1"]
```

## Hubs

The most connected functions: where a change reaches furthest.

| Function | Where | Called by | Calls |
|---|---|---|---|
| `main()` | `install.sh:798` | 0 | 17 |
| `select_apps()` | `install.sh:556` | 1 | 11 |
| `info()` | `install.sh:50` | 11 | 0 |
| `warn()` | `install.sh:51` | 11 | 0 |
| `die()` | `install.sh:52` | 8 | 0 |
| `step()` | `install.sh:49` | 8 | 0 |
| `configure_app()` | `install.sh:703` | 1 | 6 |
| `configure_globals()` | `install.sh:437` | 1 | 6 |
| `fetch_adleros()` | `install.sh:333` | 1 | 6 |
| `firewall_setup()` | `install.sh:251` | 1 | 5 |
| `host_packages()` | `install.sh:145` | 1 | 4 |
| `install_agent()` | `install.sh:390` | 1 | 4 |
| `start_app()` | `install.sh:716` | 1 | 4 |
| `confirm()` | `install.sh:67` | 3 | 1 |
| `write_env()` | `install.sh:625` | 1 | 3 |

```mermaid
flowchart LR
    n_install_main["main()"]
    n_install_select_apps["select_apps()"]
    n_install_info["info()"]
    n_install_warn["warn()"]
    n_install_die["die()"]
    n_install_step["step()"]
    n_install_configure_app["configure_app()"]
    n_install_configure_globals["configure_globals()"]
    n_install_fetch_adleros["fetch_adleros()"]
    n_install_firewall_setup["firewall_setup()"]
    n_install_host_packages["host_packages()"]
    n_install_install_agent["install_agent()"]
    n_install_start_app["start_app()"]
    n_install_confirm["confirm()"]
    n_install_write_env["write_env()"]
    n_install_main --> n_install_die
    n_install_main --> n_install_fetch_adleros
    n_install_main --> n_install_host_packages
    n_install_main --> n_install_firewall_setup
    n_install_main --> n_install_install_agent
    n_install_main --> n_install_configure_globals
    n_install_main --> n_install_select_apps
    n_install_main --> n_install_step
    n_install_main --> n_install_configure_app
    n_install_main --> n_install_info
    n_install_main --> n_install_start_app
    n_install_select_apps --> n_install_step
    n_install_select_apps --> n_install_info
    n_install_select_apps --> n_install_warn
    n_install_select_apps --> n_install_die
    n_install_select_apps --> n_install_confirm
    n_install_configure_app --> n_install_die
    n_install_configure_app --> n_install_write_env
    n_install_configure_globals --> n_install_step
    n_install_configure_globals --> n_install_die
    n_install_configure_globals --> n_install_info
    n_install_fetch_adleros --> n_install_step
    n_install_fetch_adleros --> n_install_info
    n_install_fetch_adleros --> n_install_warn
    n_install_fetch_adleros --> n_install_die
    n_install_firewall_setup --> n_install_step
    n_install_firewall_setup --> n_install_warn
    n_install_firewall_setup --> n_install_info
    n_install_firewall_setup --> n_install_confirm
    n_install_host_packages --> n_install_step
    n_install_host_packages --> n_install_die
    n_install_host_packages --> n_install_info
    n_install_host_packages --> n_install_warn
    n_install_install_agent --> n_install_step
    n_install_install_agent --> n_install_info
    n_install_install_agent --> n_install_warn
    n_install_install_agent --> n_install_die
    n_install_start_app --> n_install_warn
    n_install_start_app --> n_install_info
    n_install_write_env --> n_install_info
```

## Functions

### `containers/core/vaultwarden/post-start.sh`

- `serving()` L20

### `install.sh`

- `step()` L49
- `info()` L50
- `warn()` L51
- `die()` L52
- `interactive()` L57
- `ask()` L60 → `interactive()`
- `confirm()` L67 → `interactive()`
- `env_file_set()` L78
- `set_env()` L98 → `env_file_set()`
- `conf_get()` L100
- `load_env()` L107
- `env_vars()` L119
- `gen_pass()` L121
- `fill_secrets()` L124 → `gen_pass()`
- `load_catalog()` L134
- `app_dir()` L141
- `host_packages()` L145 → `step()`, `die()`, `info()`, `warn()`
- `physical_nics()` L218
- `write_docker_user_block()` L221 → `warn()`
- `firewall_setup()` L251 → `step()`, `warn()`, `info()`, `confirm()`, `write_docker_user_block()`
- `free_dns_port()` L292 → `info()`, `warn()`
- `choose_adleros()` L317 → `confirm()`
- `fetch_adleros()` L333 → `step()`, `choose_adleros()`, `info()`, `conf_get()`, `warn()`, `die()`
- `adleros_installer()` L380 → `warn()`
- `install_agent()` L390 → `step()`, `info()`, `warn()`, `die()`
- `configure_globals()` L437 → `step()`, `conf_get()`, `ask()`, `die()`, `env_file_set()`, `info()`
- `adleros_apps()` L496
- `apps_chosen()` L507
- `app_menu()` L511 → `adleros_apps()`, `info()`
- `select_apps()` L556 → `step()`, `conf_get()`, `apps_chosen()`, `adleros_apps()`, `info()`, `warn()`, `app_menu()`, `die()`, `interactive()`, `confirm()`, +1
- `make_storage()` L606 → `die()`
- `globals_block()` L615
- `write_env()` L625 → `globals_block()`, `fill_secrets()`, `info()`
- `make_mount_dirs()` L657
- `render_templates()` L667 → `env_vars()`, `load_env()`
- `run_hook()` L691 → `load_env()`
- `configure_app()` L703 → `app_dir()`, `die()`, `write_env()`, `render_templates()`, `make_mount_dirs()`, `run_hook()`
- `start_app()` L716 → `app_dir()`, `run_hook()`, `warn()`, `info()`
- `reload_nginx()` L737 → `warn()`
- `summary()` L747 → `step()`, `warn()`
- `main()` L798 → `die()`, `load_catalog()`, `fetch_adleros()`, `host_packages()`, `firewall_setup()`, `free_dns_port()`, `install_agent()`, `configure_globals()`, `select_apps()`, `make_storage()`, +7
