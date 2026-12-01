# CHANGELOG

## v0.2.5 - 2026-12-01

### What's Changed

- fix(renovate): skip minimum release age for GitHub Actions digest updates @brpaz (#46)
- ci: use Python 3.13 @brpaz (#47)
- chore(renovate): upgrade config to best-practices structure @brpaz (#29)

#### 🐛 Bug Fixes

- fix(deps): move to molecule-plugins for ansible-core 2.19+ support @brpaz (#40)

#### 🧩 Dependency Updates

<details>
<summary>12 changes</summary>
- chore(deps): update github actions @[renovate[bot]](https://github.com/apps/renovate) (#41)
- chore(deps): update dependency ansible-core to ~=2.22.0 @[renovate[bot]](https://github.com/apps/renovate) (#42)
- chore(deps): update dependency molecule to ~=26.11.1 @[renovate[bot]](https://github.com/apps/renovate) (#44)
- chore(deps): update dependency ansible-lint to ~=26.11.1 @[renovate[bot]](https://github.com/apps/renovate) (#43)
- chore(deps): update dependency molecule-plugins to ~=26.11.0 @[renovate[bot]](https://github.com/apps/renovate) (#45)
- chore(renovate): production-grade automerge and grouping @brpaz (#39)
- chore(deps): update dependency pytest to ~=9.2.0 @[renovate[bot]](https://github.com/apps/renovate) (#38)
- chore(deps): update dependency molecule to ~=26.10.0 @[renovate[bot]](https://github.com/apps/renovate) (#35)
- chore(deps): update dependency ansible-lint to ~=26.10.0 @[renovate[bot]](https://github.com/apps/renovate) (#34)
- chore(deps): update dependency molecule to ~=26.9.0 @[renovate[bot]](https://github.com/apps/renovate) (#32)
- chore(deps): update dependency ansible-lint to ~=26.9.0 @[renovate[bot]](https://github.com/apps/renovate) (#31)
- chore(deps): pin dependencies @[renovate[bot]](https://github.com/apps/renovate) (#30)

</details>
**Full Changelog**: <https://github.com/brpaz/ansible-role-swarm_grafana_alloy/compare/v0.2.4...v0.2.5>
## v0.2.4 - 2026-09-06

### What's Changed

- chore(renovate): automerge minor/patch, group github-actions, min release age @brpaz (#27)

#### 🧩 Dependency Updates

<details>
<summary>7 changes</summary>
- chore(deps): update dependency pytest to v9 @[renovate[bot]](https://github.com/apps/renovate) (#19)
- chore(deps): update dependency ansible-lint to v26 @[renovate[bot]](https://github.com/apps/renovate) (#21)
- chore(deps): update dependency molecule to v26 @[renovate[bot]](https://github.com/apps/renovate) (#22)
- chore(deps): update github-actions to v7 @[renovate[bot]](https://github.com/apps/renovate) (#28)
- chore(deps): update dependency ansible-lint to ~=25.12.2 @[renovate[bot]](https://github.com/apps/renovate) (#13)
- chore(deps): update dependency molecule to ~=25.12.0 @[renovate[bot]](https://github.com/apps/renovate) (#14)
- chore(deps): update dependency docker to ~=7.2.0 @[renovate[bot]](https://github.com/apps/renovate) (#25)
</details>
**Full Changelog**: <https://github.com/brpaz/ansible-role-swarm_grafana_alloy/compare/v0.2.3...v0.2.4>
## v0.2.3 - 2025-06-09
### What's Changed

- fix: cadvisor metrics not being reported due to missing volume mounts @brpaz (#11)

#### 🧩 Dependency Updates

- chore(deps): update dependency pytest to ~=8.4.0 @[renovate[bot]](https://github.com/apps/renovate) (#9)
- chore(deps): update dependency molecule to ~=25.5.0 @[renovate[bot]](https://github.com/apps/renovate) (#8)
- chore(deps): update dependency ansible-lint to ~=25.5.0 @[renovate[bot]](https://github.com/apps/renovate) (#7)
  **Full Changelog**: [https://github.com/brpaz/ansible-role-swarm_grafana_alloy/compare/v0.2.2...v0.2.3](https://github.com/brpaz/ansible-role-swarm_grafana_alloy/compare/v0.2.2...v0.2.3)

## v0.2.2 - 2025-06-01

### What's Changed

- Fix/postgres @brpaz (#6)
  **Full Changelog**: [https://github.com/brpaz/ansible-role-swarm_grafana_alloy/compare/v0.2.1...v0.2.2](https://github.com/brpaz/ansible-role-swarm_grafana_alloy/compare/v0.2.1...v0.2.2)

## v0.2.1 - 2025-06-01

### What's Changed

#### ⚠️ Maintenance

- fix: postgres template indentation @brpaz (#5)
  **Full Changelog**: [https://github.com/brpaz/ansible-role-swarm_grafana_alloy/compare/v0.2.0...v0.2.1](https://github.com/brpaz/ansible-role-swarm_grafana_alloy/compare/v0.2.0...v0.2.1)

## v0.2.0 - 2025-06-01

### What's Changed

#### 🚀 Features

- feat: add support for postgres exporter autodiscovery configuration @brpaz (#4)
  **Full Changelog**: [https://github.com/brpaz/ansible-role-swarm_grafana_alloy/compare/v0.1.4...v0.2.0](https://github.com/brpaz/ansible-role-swarm_grafana_alloy/compare/v0.1.4...v0.2.0)

## v0.1.4 - 2025-05-31

### What's Changed

- fix(integration-postgres): wrong data source names variable name @brpaz (#3)
  **Full Changelog**: [https://github.com/brpaz/ansible-role-swarm_grafana_alloy/compare/v0.1.3...v0.1.4](https://github.com/brpaz/ansible-role-swarm_grafana_alloy/compare/v0.1.3...v0.1.4)

## v0.1.3 - 2025-05-31

### What's Changed

#### 🐛 Bug Fixes

- fix: rewrite way of loading multiple config files @brpaz
  **Full Changelog**: [https://github.com/brpaz/ansible-role-swarm_grafana_alloy/compare/v0.1.2...v0.1.3](https://github.com/brpaz/ansible-role-swarm_grafana_alloy/compare/v0.1.2...v0.1.3)

## v0.1.2 - 2025-05-31

### What's Changed

#### 🐛 Bug Fixes

- fix: wrong traefik integration variable names @brpaz (#2)

#### ⚠️ Maintenance

- ci(github-actions): fix galaxy branch @brpaz (#1)
  **Full Changelog**: [https://github.com/brpaz/ansible-role-swarm_grafana_alloy/compare/v0.1.1...v0.1.2](https://github.com/brpaz/ansible-role-swarm_grafana_alloy/compare/v0.1.1...v0.1.2)

## v0.1.1 - 2025-05-25

### What's Changed

#### ⚠️ Maintenance

- ci(github-actions): fix galaxy branch @brpaz (#1)
  **Full Changelog**: [https://github.com/brpaz/ansible-role-swarm-grafana-alloy/compare/v0.1.0...v0.1.1](https://github.com/brpaz/ansible-role-swarm-grafana-alloy/compare/v0.1.0...v0.1.1)

## v0.1.0 - 2025-05-25

### What's Changed

* Initial commit
  **Full Changelog**: [https://github.com/brpaz/ansible-role-swarm-grafana-alloy/compare/...v0.1.0](https://github.com/brpaz/ansible-role-swarm-grafana-alloy/compare/...v0.1.0)
