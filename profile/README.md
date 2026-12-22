```python
                                  /00
                                  |__/
  /000000  /000000/0000  /0000000  /00
 /00__  00| 00_  00_  00| 00__  00| 00
| 00  \ 00| 00 \ 00 \ 00| 00  \ 00| 00
| 00  | 00| 00 | 00 | 00| 00  | 00| 00
|  000000/| 00 | 00 | 00| 00  | 00| 00
 \______/ |__/ |__/ |__/|__/  |__/|__/

           /00                 /00 /00
          | 00                | 00| 00
  /0000000| 0000000   /000000 | 00| 00
 /00_____/| 00__  00 /00__  00| 00| 00
|  000000 | 00  \ 00| 00000000| 00| 00
 \____  00| 00  | 00| 00_____/| 00| 00
 /0000000/| 00  | 00|  0000000| 00| 00
|_______/ |__/  |__/ \_______/|__/|__/
```

# About

`omnishell` is the home of the [Omni framework](https://github.com/omnishell/omni), a speed-optimized, modular shell framework and environment manager for Bash. The organization maintains the core framework, official providers and contexts, and a collection of tools built for daily development and system workflows.

# Repositories

## Core

| Repository | Description |
| :--- | :--- |
| [`omni`](https://github.com/omnishell/omni) | Core framework and environment manager for Bash |
| [`provider`](https://github.com/omnishell/provider) | Official provider catalog for Omni tools and contexts |
| [`contexts`](https://github.com/omnishell/contexts) | Official shared contexts collection |
| [`tools`](https://github.com/omnishell/tools) | Official tools repository |

## Tools

| Tool | Description |
| :--- | :--- |
| [`debug`](https://github.com/omnishell/debug) | Operating system debugger and system inspector |
| [`hardware`](https://github.com/omnishell/hardware) | Device manager for displays, networks, Bluetooth, USB, PCI, audio, power, input, and cameras |
| [`finance`](https://github.com/omnishell/finance) | Personal finance, balance, and reporting manager |
| [`g`](https://github.com/omnishell/g) | Interactive Git workflow manager |
| [`mail`](https://github.com/omnishell/mail) | IMAP/SMTP email, drafts, and contacts client |
| [`otp`](https://github.com/omnishell/otp) | Multi-factor authentication code generator and secret manager |
| [`preprint`](https://github.com/omnishell/preprint) | Academic preprint and publication manager |
| [`prj`](https://github.com/omnishell/prj) | Language-agnostic project and package manager |
| [`social`](https://github.com/omnishell/social) | Social media content, template, and LinkedIn publishing manager |
| [`web`](https://github.com/omnishell/web) | Browser, bookmark, protocol, and search manager |
| [`wiki`](https://github.com/omnishell/wiki) | Static site and personal wiki generator |

# Quick Start

```bash
git clone https://github.com/omnishell/omni.git ~/.omni/core
cd ~/.omni/core
./install

omni providers install omni
omni tools use debug --provider omni
```

# Docs

For framework documentation, see the [`omni` docs](https://github.com/omnishell/omni/tree/main/docs) or execute `omni doc`. Tool documentation lives in each tool's `docs/` directory and can be opened with `omni doc <tool>`.
