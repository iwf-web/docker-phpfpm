# Changelog

`8.4-9` (2026-12-17)
- fix: the merge for 8.4-8 accidentally switched the base image to PHP 8.5 (`php:8.5-fpm-bookworm`), disabled opcache and changed the imagick ref - restored PHP 8.4
- fix: `DOCKER_LATEST_TAG` pointed to `8.5-latest` instead of `8.4-latest`

`8.4-8` (2026-12-15)
- allow /status endpoint to be published and consumed as metrics endpoint in the cluster
- activate the access log with metrics for each request

`8.4-7` (2026-05-26)
- fix env variable handling in cron jobs to support variables with '#' character / clarify env var handling in docs

`8.4-6` (2026-04-29)
- add /status endpoint for debugging purposes, queryable locally with `cgi-fcgi`

`8.4-5` (2026-01-19)
- fix php-fpm `listen` directive due to base image changes

`8.4-4` (2025-06-17)
- add `screen` command

`8.4-3` (2025-02-10)
- point CMD to default supervisor config

`8.4-2` (2025-01-09)
- add stdout logging

`8.4-0` (2024-11-25)
- new PHP 8.4 branch

`8.3-2` (2024-05-03)
- fix enable-xdebug-cli command for new dev stack
- mitigation for CVE-2024-2961

`8.3-1` (2023-12-20)
- enable multi platform build

`8.3-0` (2023-11-09)
- new PHP 8.3 branch

`8.2-5` (2023-11-09)
- increase value of max_input_vars to 1500

`8.2-4` (2023-10-24)
- update to Debian bookworm base image
- remove ruby packages
- uninstall netcat after startup
- install newest composer version

`8.2-3` (2023-06-08)
- install ca-certificates package

`8.2-2` (2023-03-17)
- install OS security updates on each build

`8.2-1` (2022-12-20)
- "fix" for GIT issue CVE-2022-24765 with local development

`8.2-0` (2022-12-09)
-- new PHP 8.2 branch

`8.0.1` (2021-12-16)
-- new PHP 8.1 branch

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
