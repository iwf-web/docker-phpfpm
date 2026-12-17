# Changelog

`8.1-15` (2026-12-17)
- fix: `DOCKER_LATEST_TAG` pointed to `8.5-latest` instead of `8.1-latest` (introduced by the merge of the status/logging changes)

`8.1-14` (2026-12-15)
- allow /status endpoint to be published and consumed as metrics endpoint in the cluster
- activate the access log with metrics for each request

`8.1-12` (2026-11-20)
- patch PHP 8.1.34 with the security backports from Ondřej Surý's php8.1 package up to 8.1.34-14 (fixes from PHP 8.2.31 to 8.2.36 and 8.3.19)
- `session.upload_progress.enabled` is now off by default (CVE-2026-115560)

`8.1-11` (2026-10-22)
- patch PHP 8.1.34 against CVE-2026-109618 and CVE-2026-109619 (PHP security team backport)

`8.1-10` (2025-02-10)
- point CMD to default supervisor config

`8.1-9` (2024-05-03)
- fix enable-xdebug-cli command for new dev stack 
- mitigation for CVE-2024-2961

`8.1-8` (2023-12-20)
- add multi platform build

`8.1-7` (2023-11-09)
- increase value of max_input_vars to 1500

`8.1-6` (2023-10-24)
- update to Debian bookworm base image
- remove ruby packages
- uninstall netcat after startup
- install newest composer version

`8.1-5` (2023-03-17)
- install Debian security updates on each build

`8.1-4` (2022-12-20)
- "fix" for GIT issue CVE-2022-24765 in local development

`8.1-3` (2022-10-24)
- update composer to v2.4.3

`8.1-2` (2022-03-31)
- adjust php-fpm config to allow more servers processes

`8.1-1` (2021-12-16)
- new PHP 8.1 branch

`8.0-3` (2021-10-07)
- add webp support

`8.0-2` (2021-10-07)
- "latest" tag fix

`8.0-1` (2021-10-07)
- new PHP 8.0 branch based on the latest 7.4.6 image

`7.4.6` (2021-03-01)
- get rid pf "sudo su" after container startup
- update `enable-xdebug-cli` script to be compatible with XDebug 3

`7.4.5` (2020-10-28)
- install composer 1 instead of the newest (2)

`7.4.4` (2020-07-20)
- set PHP memory_limit to -1 because we set memory limits through Docker

`7.4.3` (2020-04-15)
- add CLEAR_SESSIONS_IN

`7.4-2` (2020-03-06)
- Bugfix user-switch

`7.4-1` (2019-12-17)
- Initial releases for PHP 7.4


...
