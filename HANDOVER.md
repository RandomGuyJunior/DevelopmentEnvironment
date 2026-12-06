# Independent Modded BAR — operator handover

This is the entry point for deploying an independent installation, not a record of development. Existing deployment workflows target the original infrastructure and are not portable installers.

## Components and installation order

1. [Rapid hosting](https://github.com/RandomGuyJunior/rapid-hosting): follow its Ansible playbook and builder documentation; configure your own HTTPS package repository and build credentials.
2. [Modded-TEI](https://github.com/RandomGuyJunior/Modded-TEI): provision the lobby and database using its local setup guide or upstream Ansible instructions. Read the fork-specific deployment caveats below before exposing it.
3. [SPADS](https://github.com/RandomGuyJunior/SPADS): follow INSTALL.md, install compatible Recoil and game packages, configure lobby endpoint, bot account, battle ports and data directories. Verify the fork-specific mod and map integration before enabling public battles.
4. [MultiplayerMaps](https://github.com/RandomGuyJunior/MultiplayerMaps): provision archive hosting and indexer; configure the deployment account, catalog and lookup endpoints. Follow its README for local and remote archives.
5. [DevelopmentEnvironment](https://github.com/RandomGuyJunior/DevelopmentEnvironment): publish selected mod packages and serve mods.json. Replace original Rapid URLs with your own.
6. [Modded-Chobby](https://github.com/RandomGuyJunior/Modded-Chobby): configure the lobby, mod catalog, Rapid and map endpoints; publish the client package.
7. [spring-launcher](https://github.com/RandomGuyJunior/spring-launcher): configure distribution endpoints and build installers; use a fresh Windows installation for acceptance testing. Linux AppImage is a test build.
8. Inspect [randomguy-hosting](https://github.com/RandomGuyJunior/randomguy-hosting) for infrastructure-specific configuration; it supplies the randomguy-hosting:test foundation game referenced by Chobby and launcher; its publication and installation procedure still require review.

Before deployment, inventory every original hostname, IP, SSH user, absolute path and credential reference. Replace site-specific values consistently across server and client. Provision DNS, TLS, firewall rules, persistent storage, backups and dedicated service accounts. Do not copy private keys or database credentials from the original installation.

## TEI: current deployment versus production

The current setup is reported by the project owner to run a development server in rootless Podman with hardcoded IP workarounds. Rootful Podman networking or another properly configured production deployment is a proposed migration, not an implemented fix. The exact IP locations and production migration procedure still require code/configuration review.

The [deployment workflow](https://github.com/RandomGuyJunior/Modded-TEI/blob/main/.github/workflows/deploy.yml) is an update mechanism, not a first-install mechanism. It requires DEPLOY_HOST, DEPLOY_SSH_KEY and DEPLOY_KNOWN_HOSTS, a hardcoded SSH account, ~/BAR-Devtools/teiserver, a running bar-devtools-teiserver-1 container, /app/lib and /app/assets bind mounts and /app/.devtools/.initialized. It transfers runtime code and restarts the container; it excludes account_import.ex and secret configuration. Adapt these assumptions before use. Back up the database and verify authentication, lobby connections and restart persistence. Previous SSH authentication failures have not been reverified.

## SPADS and manual mods

Use the fork rather than assuming upstream SPADS includes the custom RapidMods and map resolution changes. Intended fork functionality includes custom Rapid sources, mod selection and BAR-first map lookup with custom-host fallback. The inspected RapidMods plugin supports !mod <rapidTag> (download; ordinary users vote) and !modactivate (prepare a wrapper from all recorded downloaded mods). It does not activate the wrapper in the current battle. It registers rapid-mods-v1, reconciles installed manifests and publishes inventory. See [plugin source](https://github.com/RandomGuyJunior/SPADS/blob/master/plugins/officials/RapidMods/RapidMods.pm) and [in-place switching design](https://github.com/RandomGuyJunior/SPADS/blob/master/deploy/IN_PLACE_GAME_SWITCH.md). In-place switching is unfinished. The plugin hardcodes /srv/spads/var/rapidmods-downloaded.json and /srv/spads/deploy helper paths. The [deployment workflow](https://github.com/RandomGuyJunior/SPADS/blob/master/.github/workflows/deploy-spads.yml) stages the downloader, discovery and catalog helpers but does not stage every activation helper; verify resolve-installed-rapid.py and generate-modded-game.py separately.

The Mod Hub is optional. For manual hosting, install a valid .sd7/.sdz game archive or Rapid package in the Recoil data directories visible to SPADS/unitsync, install its engine dependencies, refresh game discovery and configure the battle to use the exact discovered game version. Players must have the same game and dependencies. Test discovery, joining and launch without relying on the catalog UI. Exact fork-specific commands remain unverified.

## Client and content

The launcher [modded profiles](https://github.com/RandomGuyJunior/spring-launcher/blob/master/data/modded-config.json) configure manual-win and manual-linux to download modded-chobby:test and randomguy-hosting:test from custom Rapid, launch --menu rapid://modded-chobby:test, and prioritize custom Rapid before BAR repositories. Replace these endpoints and tags consistently. The [chobby_config.json](https://github.com/RandomGuyJunior/spring-launcher/blob/master/data/chobby_config.json) currently contains the upstream BAR lobby endpoint; verify effective runtime overrides rather than assuming this file points to the independent server. The launcher README documents Windows installer bootstrapping, custom Rapid and map handling, and a Linux test AppImage. The mod catalog README documents installation, recursive dependencies, uninstall protection and preservation of shared Rapid pool files. Catalog dependencies are distinct from modinfo.lua engine dependencies. Version constraints and orphan dependency cleanup are not supported. Disabling is not uninstalling. See the [mod authoring README](https://github.com/RandomGuyJunior/DevelopmentEnvironment#readme) for schema and packaging.

The [map README](https://github.com/RandomGuyJunior/MultiplayerMaps#readme) documents local archives, remote HTTPS archives, validation, deployment and indexer recovery. Server discovery does not establish that all client map menus work. Its workflow uses the spads-production environment and SPADS_DEPLOY_HOST, SPADS_DEPLOY_USER, SPADS_DEPLOY_SSH_KEY and SPADS_DEPLOY_KNOWN_HOSTS. Adapt paths and service permissions. Removing a manifest entry does not delete the archive.

Chobby [local Mod Hub](https://github.com/RandomGuyJunior/Modded-Chobby/blob/master/LuaMenu/widgets/gui_mods_window.lua) hardcodes the GitHub raw catalog URL, filters dev-mods: tags, stores install/enable state, queues update checks for installed moving tags and builds a skirmish wrapper from enabled mods. Its [lobby Mods tab](https://github.com/RandomGuyJunior/Modded-Chobby/blob/master/LuaMenu/widgets/gui_lobby_mods_window.lua) is capability-gated, handles pending selections and serial server downloads; it does not establish completed in-place game switching. The [configuration component](https://github.com/RandomGuyJunior/Modded-Chobby/blob/master/LuaMenu/widgets/chobby/components/configuration.lua) exposes runtime server address/port overrides and resolves randomguy-hosting:test as default game.

TEI also documents a separate [VM-side cron deployer](https://github.com/RandomGuyJunior/Modded-TEI/blob/main/deployment/README-auto-deploy.md). Its documented vm-auto-deploy.sh is absent from the inspected default-branch tree; do not rely on that procedure until restored or verified. The [entrypoint](https://github.com/RandomGuyJunior/Modded-TEI/blob/main/deployment/teiserver-entrypoint.sh) invokes mix teiserver.fakedata on first initialization; protect existing databases and never remove the initialization marker casually.

## Acceptance checklist (not yet certified)

- Fresh deployment using only new infrastructure and credentials.
- Rapid publication and download of exact game/client versions.
- Windows bootstrap; Linux separately.
- TEI login, SPADS connection, restart and persistence.
- Mod Hub install, dependency handling, enable/disable and uninstall.
- Manual server mod installation and multiplayer without Mod Hub.
- Standard and custom map selection, download, joining and launch.
- Warhammer startup past Finalizing Models; reduced archive size alone does not establish GPU texture memory compatibility.
- Verify automated deployment and rollback; review licenses and third-party assets before redistribution.

This handover is a baseline. Exact SPADS/Chobby fork configuration, hosting bootstrap, production TEI migration and end-to-end validation are outstanding; do not treat it as a tested turnkey installation guide.
