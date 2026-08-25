# Helix config

Personal Helix configuration: `config.toml` (editor settings) and `languages.toml`
(language servers + formatters).

`config.toml` is deliberately minimal — everything not listed below is left at the
Helix default, including the whole keymap:

| Setting                 | Value                                        |
| ----------------------- | -------------------------------------------- |
| `theme`                 | `gruvbox_dark_hard`                          |
| `editor.true-color`     | `true` — force 24-bit color                  |
| `editor.cursor-shape`   | bar in insert and normal, underline in select |
| `editor.search.smart-case` | `false` — searches are always case-sensitive |

`languages.toml` configures 17 languages. `auto-format` is off everywhere, so
formatting only runs on `:format`.

## Getting this config

Helix reads its config from `~/.config/helix`, so clone straight into it:

```bash
git clone https://github.com/J0Ss3/helix-conf.git ~/.config/helix
```

If `~/.config/helix` already exists, move it aside first:

```bash
mv ~/.config/helix ~/.config/helix.bak
git clone https://github.com/J0Ss3/helix-conf.git ~/.config/helix
```

Check what is missing at any time:

```bash
hx --health            # all languages
hx --health cpp        # one language
```

## 0. Install everything — copy and paste

One block per distro: editor, every language server and every formatter this
config references, except `jdtls` and `terraform-ls` (third-party repo / manual
download — see the Java and Terraform subsections of section 4).

**Fedora**

```bash
sudo dnf install -y helix nodejs npm python3-pip cargo rustfmt rust-analyzer \
    clang-tools-extra lldb shfmt bear java-latest-openjdk-devel &&
npm install -g --prefix ~/.local \
    bash-language-server pyright vscode-langservers-extracted \
    typescript-language-server typescript @angular/language-server \
    dockerfile-language-server-nodejs yaml-language-server intelephense \
    sql-language-server prettier sql-formatter &&
pip install --user ruff black &&
hx --health
```

**Debian / Ubuntu**

```bash
sudo apt update && sudo apt install -y helix nodejs npm python3-pip cargo rustfmt rust-analyzer \
    clangd clang-format lldb shfmt bear default-jdk &&
npm install -g --prefix ~/.local \
    bash-language-server pyright vscode-langservers-extracted \
    typescript-language-server typescript @angular/language-server \
    dockerfile-language-server-nodejs yaml-language-server intelephense \
    sql-language-server prettier sql-formatter &&
pip install --user ruff black &&
hx --health
```

`~/.local/bin` must be on `$PATH`, otherwise none of the npm and pip binaries are
found. Restart Helix afterwards — servers are only spawned at startup.

The sections below explain each piece and cover the two manual installs.

## 1. Editor

**Fedora**

```bash
sudo dnf install helix
```

**Debian / Ubuntu** (in the repos from Debian 13 / Ubuntu 24.10 onward)

```bash
sudo apt install helix
```

Older Debian/Ubuntu — use the PPA or the prebuilt binary:

```bash
sudo add-apt-repository ppa:maveonair/helix-editor && sudo apt update && sudo apt install helix
```

## 2. Prerequisites for the language servers

Most servers ship as npm packages, so Node.js is required. Python and Rust
tooling covers the rest.

**Fedora**

```bash
sudo dnf install nodejs npm python3-pip cargo rustfmt
```

**Debian / Ubuntu**

```bash
sudo apt install nodejs npm python3-pip cargo rustfmt
```

## 3. C / C++ — clangd

This is the one this config assumes is present.

**Fedora**

```bash
sudo dnf install clang-tools-extra lldb
```

**Debian / Ubuntu**

```bash
sudo apt install clangd clang-format lldb
```

`clang-tools-extra` / `clangd` provide both `clangd` and `clang-format`; `lldb`
provides `lldb-dap` for debugging.

clangd needs a `compile_commands.json` in the project root to resolve includes.
Generate it with one of:

```bash
cmake -S . -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON && ln -sf build/compile_commands.json .
bear -- make        # for plain Makefile projects (dnf/apt install bear)
```

Without it clangd falls back to single-file mode and reports missing headers.

## 4. Remaining language servers

Same commands on both distros once Node.js and pip are installed.

Installing to `~/.local` keeps npm out of `/usr` and avoids `sudo`:

```bash
# npm-based servers
npm install -g --prefix ~/.local \
  bash-language-server \
  pyright \
  vscode-langservers-extracted \
  typescript-language-server typescript \
  @angular/language-server \
  dockerfile-language-server-nodejs \
  yaml-language-server \
  intelephense \
  sql-language-server \
  prettier \
  sql-formatter

# Python
pip install --user ruff black

# Rust
rustup component add rust-analyzer rustfmt
# or, without rustup: sudo dnf install rust-analyzer rustfmt
#                     sudo apt install rust-analyzer rustfmt
```

`vscode-langservers-extracted` provides `vscode-html-language-server`,
`vscode-css-language-server` and `vscode-eslint-language-server` in one package.

### Java — jdtls

**Fedora**

```bash
sudo dnf install java-latest-openjdk-devel
```

**Debian / Ubuntu**

```bash
sudo apt install default-jdk
```

jdtls itself is not packaged; install the Eclipse JDT language server manually
and put its launcher on `$PATH`:

```bash
curl -L -o /tmp/jdtls.tar.gz https://download.eclipse.org/jdtls/snapshots/jdt-language-server-latest.tar.gz
mkdir -p ~/.local/share/jdtls && tar -xzf /tmp/jdtls.tar.gz -C ~/.local/share/jdtls
ln -sf ~/.local/share/jdtls/bin/jdtls ~/.local/bin/jdtls
```

### Terraform — terraform-ls

**Fedora**

```bash
sudo dnf config-manager addrepo --from-repofile=https://rpm.releases.hashicorp.com/fedora/hashicorp.repo
sudo dnf install terraform terraform-ls
```

**Debian / Ubuntu**

```bash
wget -O- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install terraform terraform-ls
```

## 5. Formatters not covered above

| Tool                 | Fedora                              | Debian / Ubuntu                      |
| -------------------- | ----------------------------------- | ------------------------------------ |
| `shfmt`              | `sudo dnf install shfmt`            | `sudo apt install shfmt`             |
| `google-java-format` | download the jar from the [releases page](https://github.com/google/google-java-format/releases) and wrap it in a shell script on `$PATH` | same |

`~/.local/bin` must be on `$PATH` for the pip and manual installs above.
