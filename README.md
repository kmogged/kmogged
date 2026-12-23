# Kevin Mogged

Infrastructure engineer in Minneapolis. Nixpkgs maintainer since December 2024. NixOS on a
production fleet and on my own machines.

## nixpkgs

Maintainer of `buckets`.

| PR | What | State |
|---|---|---|
| [#346573](https://github.com/NixOS/nixpkgs/pull/346573) | buckets: init at 0.75.0 | merged |
| [#407486](https://github.com/NixOS/nixpkgs/pull/407486) | buckets: 0.75.0 -> 0.80.0 | merged |

The first attempt at `buckets` was rejected. The second one merged.

[#589135](https://github.com/NixOS/nixpkgs/pull/589135) is open: `sidfactory2`, a C64 music tracker.
Needs a reviewer. Builds on x86_64-linux, aarch64-linux, aarch64-darwin.

## How I work

Agents for boilerplate, review for everything else. Nothing ships that I cannot explain. The label
is on the PRs and the bodies say so.

## Elsewhere

DevOps at an e-commerce company. NixOS fleet upgrades behind load balancer health checks and staged
rollouts, CI/CD, Terraform. The guard pattern is in `nixos-config`.

resume@jungleshell.com
