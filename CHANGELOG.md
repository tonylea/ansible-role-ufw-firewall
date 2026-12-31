# Changelog

All notable changes to this project will be documented in this file. See [commit-and-tag-version](https://github.com/absolute-version/commit-and-tag-version) for commit guidelines.

## [1.0.3](https://github.com/tonylea/ansible-role-ufw-firewall/compare/v1.0.2...v1.0.3) (2026-12-31)

### Bug Fixes

* stop a dry run skipping the package tasks when python3-apt is missing ([8169215](https://github.com/tonylea/ansible-role-ufw-firewall/commit/8169215cf3653546ac19e0af4957f8aeead7b78a))

## [1.0.2](https://github.com/tonylea/ansible-role-ufw-firewall/compare/v1.0.1...v1.0.2) (2026-12-31)

### Bug Fixes

* dry-run on a host that lacks python3-apt ([7461b3e](https://github.com/tonylea/ansible-role-ufw-firewall/commit/7461b3eea3d651972c350be69cb68426fca7ae86))
* refresh the package lists in a dry run so a fresh host can find its packages ([fa8c4c7](https://github.com/tonylea/ansible-role-ufw-firewall/commit/fa8c4c76ced6b86f49ec3811e50749e0dea5e189))
* refresh the package lists in real runs too, so a fresh host finds ufw ([bed8773](https://github.com/tonylea/ansible-role-ufw-firewall/commit/bed87739a88588abb5cb02ad806f4c536aa9b565))
* skip the ufw tasks in a dry run until ufw is installed ([11235ed](https://github.com/tonylea/ansible-role-ufw-firewall/commit/11235edff10ab990652528e156cc9ca4b37ccfd4))

### Documentation

* say every run refreshes the package lists, not only a dry run ([f6b3fba](https://github.com/tonylea/ansible-role-ufw-firewall/commit/f6b3fba5ce5d6b5b705a5dcecdfb086f68f176ad))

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
