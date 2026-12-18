# Contributing

Thanks for helping improve the hongkongkiwi-selfhosted projects. Each project has its own focused test commands documented in its README and enforced by its GitHub workflow.

## General checklist

1. Fork or branch from `main` and keep changes focused on one plugin, app, or concern.
2. Run the repository's documented PHP, shell, XML/JSON, Rust, Python, and/or template tests before opening a pull request.
3. Update the repository README and CHANGELOG when behavior, configuration, or installation changes.
4. Never commit secrets, private keys, certificates, `/conf/config.xml` backups, logs, state data, `dist/` outputs, or `target/` build artifacts.
5. Keep plugin metadata (`Makefile`, `pkg-descr`, `src/opnsense/version/*`) and package scripts consistent with the other public repositories.

## Common OPNsense plugin checks

```sh
# PHP syntax and unit tests (where tests exist)
find src tests -name '*.php' -print0 | xargs -0 -n1 php -l
[ -f tests/php_unit_test.php ] && php tests/php_unit_test.php

# Shell syntax
for f in scripts/*.sh src/etc/rc.d/* src/etc/rc.syshook.d/start/*; do
  [ -f "$f" ] && sh -n "$f"
done
```

Repository-specific FreeBSD/VM builds are documented in each README; use the matching release workflow as the reference for package builds.
