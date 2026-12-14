# Changelog

All notable changes to this project will be documented in this file. See [commit-and-tag-version](https://github.com/absolute-version/commit-and-tag-version) for commit guidelines.

## [1.0.1](https://github.com/tonylea/ansible-role-ufw-firewall/compare/v1.0.0...v1.0.1) (2026-12-14)

### Bug Fixes

* retry ufw when its capability check races another ruleset change ([f932c50](https://github.com/tonylea/ansible-role-ufw-firewall/commit/f932c5043dbd9dd58040773ec2b4c91be11e3a26))

### Documentation

* add a contributing guide ([5a4439e](https://github.com/tonylea/ansible-role-ufw-firewall/commit/5a4439e3465f4c1a71e0443813e059139289ad3c))
* put each sentence of the README on its own line ([be22f9c](https://github.com/tonylea/ansible-role-ufw-firewall/commit/be22f9c312b97b86ad858d46fb0df8e94403f799))

## 1.0.0 (2026-11-08)

### Features

* block incoming traffic except rate-limited SSH from given networks ([60dc966](https://github.com/tonylea/ansible-role-ufw-firewall/commit/60dc9660dd7a88a86dd0c636e69402de508ca38a))

### Documentation

* describe the firewall the role sets up and how it is tested ([d2e958a](https://github.com/tonylea/ansible-role-ufw-firewall/commit/d2e958a4f36d8ab6e595bf573db31deb6053b13e))
