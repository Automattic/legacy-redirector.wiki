The documentation for Legacy Redirector (formerly WPCOM Legacy Redirector) has moved into the repository, where it is versioned and reviewed alongside the code.

- [README](https://github.com/Automattic/legacy-redirector#readme): what the plugin does, installation, and a quick start
- [WP-CLI commands and recipes](https://github.com/Automattic/legacy-redirector/blob/develop/docs/cli.md): bulk imports from CSV or post meta, exports, auditing broken redirects, retiring a domain
- [Configuration](https://github.com/Automattic/legacy-redirector/blob/develop/docs/configuration.md): the `manage_redirects` capability, filters, and allowing external destinations
- [Abilities and MCP clients](https://github.com/Automattic/legacy-redirector/blob/develop/docs/abilities.md): managing redirects from AI agents on WordPress 6.9 and later
- [Upgrading from 1.x to 2.0](https://github.com/Automattic/legacy-redirector/blob/develop/UPGRADING.md): what changes, and how existing redirects are migrated

## Still on 1.x?

The pages that used to be here described version 1.x, and much of what they said no longer applies to 2.0. For example, `/old-page` and `/old-page/` are now a single redirect, and the WP-CLI commands have new names. If you are still running 1.3.0, its [README](https://github.com/Automattic/legacy-redirector/blob/1.3.0/README.md) matches that release. The previous version of this page is in its revision history.