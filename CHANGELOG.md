CHANGELOG for 1.x
===================
## v1.5.0 - (2026-12-08)
### Changed
- Back to the Clever Cloud `MYSQL_ADDON_VERSION` variable, with the minor only (`8.4`), instead of `MYSQL_VERSION` (`8.4.8`) : the patch is not
  needed by Doctrine, DBAL only compares the version to the thresholds of its platforms (`8.0.0`, `8.4.0`).
  - `.env.skeleton`, `docker-compose.yml` (`mysql:${MYSQL_ADDON_VERSION}` image), `.gitlab-ci.yml` (`mysql:8.4` service and CI variable) and `README.md`.
  - `install.mk` generates `server_version: "%env(resolve:MYSQL_ADDON_VERSION)%.0"` in `doctrine.yaml` : the `.0` is required, for `version_compare()`
    `8.4` is lower than `8.4.0`, so Doctrine would pick the MySQL 8.0 platform and trigger a deprecation.

### TODO When updating
- Replace `MYSQL_VERSION=8.4.8` by `MYSQL_ADDON_VERSION=8.4` in the project `.env` (remove `MYSQL_VERSION`), update the `test` job of `.gitlab-ci.yml`
  and set `server_version: "%env(resolve:MYSQL_ADDON_VERSION)%.0"` in `config/packages/doctrine.yaml`.

## v1.4.7 - (2026-11-25)
### Changed
- `Dockerfile` make the image compatible with PHP 8.5: opcache is built into PHP core since 8.5, so `opcache` is now only installed as an extension on PHP 8.4 (`PHP_VERSION_ID < 80500`).

### Fixed
- `Dockerfile` the Symfony CLI installer changed its default install directory, so the binary is no longer found in `/root/.symfony5/bin`. Use the installer `--install-dir=/usr/local/bin` option instead of moving the binary, as it is more robust.

## v1.4.6 - (2026-11-18)
### Changed
- `.env.skeleton` bump `NODE_VERSION` from 24 to 26 (26.11.1) and add the `libatomic` package in the `Dockerfile` required by Node 26.
- Replace yarn by npm as the node package manager:
  - `Dockerfile` remove the global yarn installation.
  - `install.mk`, `bundle.mk` and `clevercloud/post_build*.sh` scripts use `npm ci` instead of `yarn install`.
  - `assets.mk` use `npm run` instead of `yarn run` for the `dev`, `watch` and `build` commands.
  - `docker.mk` the `docker-post-fetch` command now restores `package-lock.json` instead of `yarn.lock`.
  - Replace the `yarn.lock` by a `package-lock.json` and remove `yarn-error.log` from the `.gitignore`.

## v1.4.5 - (2026-10-29)
### Changed
- `install.mk` add the `make orm-show-diff` on the `make update` command to detected extra sql query (unmapped table, ...) that can lead to a desynch `orm-status`  

## v1.4.4 - (2026-10-22)
### Fixed
- `.gitlab-ci.yml` fix the coverage regex pattern to support ANSI color codes in the output and capture the `Lines:` percentage value.
- `README.md` add the missing MYSQL_VERSION in the list of variables to define when fetching the docker stack on an existing project.

## v1.4.3 - (2026-09-02)
### Fixed
- `apache.conf` add security headers (HSTS, X-Content-Type-Options, Referrer-Policy, Permissions-Policy) on all responses, and a restrictive Content-Security-Policy on static files served directly by Apache since they bypass
  the application CSP.
- `.env.skeleton` move MYSQL_VERSION from the `install.mk` directly in the .env.skeleton to better follow technology version handle by the docker stack.

## v1.4.2 - (2026-09-02)
### Fixed
- `docker-compose.yml` remove fallback version to ensure ENV variables are defined and reduce diff surface when updating them.
- `.env.skeleton` force patch version needed for doctrine/orm v3

## v1.4.1 - (2026-09-01)
### Fixed
- `docker.mk` Mount the project directory in the `docker-lint` container and pass the `Dockerfile` as an argument instead of piping it on stdin, so an eventual `.hadolint.yaml` config file at the project root is taken into account by hadolint.

## v1.4.0 - (2026-08-27)
### Added
- `docker.mk` add security scan targets (osv-scanner, hadolint, dockle) and update `docker.md` doc accordingly.
- `docker-compose.yml` allow 5173 port binding for projects using Vite as asset bundler.

### Changed
- `install.mk`, `gitlab-ci` and `docker-compose.yml` Bumped Mysql version from 8.0.44 to 8.4.8 which is the latest version available on Clever Cloud at the moment.
- `install.mk` Add double colon on the update make command to allow adding extra behavior for that command on makefile load after the install.md
- `Dockerfile` Reworked the php image on Alpine with php-fpm behind Apache (mod_proxy_fcgi) to match the Clever Cloud runtime

### Fixed
- `bundle.mk` Fix end make command on platform-core-bundle-install to call cs-fix

## v1.3.3 - (2026-08-04)
### Fixed
- CI: added `--provenance=false` to the docker build command to prevent BuildKit from attaching OCI provenance attestations, which the self-hosted registry rejected with blob unknown to registry. Images now push successfully.

## v1.3.2 - (2026-05-21)
### Fixed
- Clarify Doctrine bundle version constraints in `install.mk`

## v1.3.1 - (2026-04-17)
### Fixed
- `gitlab-ci.yml` Patch the MYSQL_VERSION for CI

## v1.3.0 - (2026-04-16)
### Changed
- `.gitlab-ci.yml` Rename `MYSQL_ADDON_VERSION` CI variable to `MYSQL_VERSION`
- `install.mk` Rename `MYSQL_ADDON_VERSION` to `MYSQL_VERSION` (value updated to `8.0.44`) in `.env` and `doctrine.yaml` generation because the patch version is now required on doctrine/orm v3
- `install.mk` Allow `doctrine/orm` v3 — removed pinned `doctrine/orm:^2.18` and `doctrine/persistence:^3.4` from composer require
- `install.mk` Pin `sebastian/diff:^7.0` to avoid conflict between `friendsofphp/php-cs-fixer:^3.94` and `nelmio/alice` (which requires v7)

## v1.2.5 - (2026-01-15)
### Added
- `bundle.mk` Call `make sfcs-fix` before finishing the platform-core-bundle-install command.

## v1.2.4 - (2026-01-15)
### Added
- `bundle.mk` Init .php-cs-fixer.dist.php from platform-bundle stubs
- `install.mk` Init composer **name** and **description** attribut.

## v1.2.3 - (2026-01-15)
### Added
- `bundle.mk` Call `make cbf` before finishing the platform-core-bundle-install command.

## v1.2.2 - (2026-01-15)
### Fixed
- `bundle.mk` Add missing copy README.md for the platform-core-bundle-install command.

## v1.2.1 - (2026-01-15)
### Fixed
- `install.mk` add var/storage/default directory creation and set permissions needed by flysystem during sb platform bundle install

## v1.2.0 - (2026-01-15)
### Changed
- `.env` Update NODE_VERSION vars to 24.11.1
- `bundle.mk` add documentation from stubs for install command and complete `install.mk` with smart commands
- `install.mk` fixed the SYMFONY_INSTALL_VERSION to 6.4 until we are ready to move to 7.4 (prerequisites handle doctrine orm 3 update & mysql 8.4)
- `docker-compose.yml` remove deprecated version attribut, comment blackfire service in favor of KCachegrind, add minio service for local S3
- `Dockerfile` add missing directory for sf command xdebug profile
- `README.md` step added to remove symfony-docker tags when installing it on an empty repository

## v1.1.2 - (2025-09-15)
### Added
- Add `set -e` to stop the script on error in Clever Cloud post build hook.

## v1.1.1 - (2025-08-18)
### Fixed
- `Dockerfile` Fix yarn installation - the `apt-key` command has been deprecated and removed in recent Debian/Ubuntu versions

## v1.1.0 - (2025-07-30)
### Changed
- `.env` Update PHP_VERSION & NODE_VERSION vars to 8.4 and 22.17
- `docker-compose` Update PHP_VERSION & NODE_VERSION default build vars to 8.4 and 22.17
- `.github/workflows/build.yaml` Update NODE_VERSION to 22.17

## v1.0.11 - (2024-12-19)
### Added
- Add make crud-fake command on bundle.mk

## v1.0.10 - (2024-12-04)
### Added
- Add make crud command on bundle.mk

## v1.0.9 - (2024-11-22)
### Added
- add doc about clevercloud know issues on Apache Content-Length header not set

## v1.0.8 - (2024-09-17)
### Added
- Add a default `robots.txt` during the install-symfony Makefile command

## v1.0.7 - (2024-08-02)
### Added
- Added php extension `gd` configuration in `Dockerfile` to work with jpeg on liip imagine bundle
### Removed
- `.gitlab-ci.yml` removed the `tags` options because it's deprecated since Gitlab 17

## v1.0.6 - (2024-02-06)
### Changed
- Ensure we still use doctrine version 2 for now because we have detected some BC break with the new version 3 such as with Sentry https://github.com/getsentry/sentry-symfony/issues/806

### Added
- Added suffix version for smartbooster install vendors 

## v1.0.5 - (2024-02-06)
### Changed
- Also add the `main` branch to the except branch for the test job

### Removed
- `deploy.mk` removed the GIT_BRANCH variable as it is not used anymore on deploy-revision

## v1.0.4 - (2024-01-18)
### Changed
- Refactor `bundle.mk` to a more targetted use case of our bundles.

### Fixed
- Create the directory config/serialization on install-symfony which is needed for our platform bundle

### Removed
- Remove unused bundle that comes with the symfony new --webapp
- Remove the `AppFixtures.php` auto generated by the doctrine/doctrine-fixtures-bundle recipes
- Mention to remove the `docs` directory on the [Setup the docker stack from an empty repository](#setup-the-docker-stack-from-an-empty-repository) README.md

## v1.0.3 - (2024-01-05)
### Added
- Add a makefile command to generate the symfony-docker.lock and mention it on the first two setup cases in the README.

### Fixed
- Remove the .github directory on the staged list files on docker-post-fetch

## v1.0.2 - (2024-01-04)
### Fixed
- Remove echo for git fetching data as it produce weird behavior while generating the symfony-docker.lock

## v1.0.1 - (2024-01-04)
### Fixed
- Fix the docker-fetch command that was too fast to properly generate the symfony-docker.lock and not fetching the tag properly
