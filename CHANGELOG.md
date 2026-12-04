# Changelog

## [0.11.0](https://github.com/k8s-servant/k8s-skills/compare/v0.10.0...v0.11.0) (2026-12-04)


### Features

* **skills:** add k8s-cluster-review ([#109](https://github.com/k8s-servant/k8s-skills/issues/109)) ([74d5a21](https://github.com/k8s-servant/k8s-skills/commit/74d5a211e1bf7cd3696b4a5ba2110d24a49f3ae7))


### Bug fixes

* **skills:** close the k8s-cluster-review follow-ups from [#109](https://github.com/k8s-servant/k8s-skills/issues/109) ([#119](https://github.com/k8s-servant/k8s-skills/issues/119)) ([fbd677d](https://github.com/k8s-servant/k8s-skills/commit/fbd677d15ff4819525521373ad883cd2c6532a37))

## [0.10.0](https://github.com/k8s-servant/k8s-skills/compare/v0.9.0...v0.10.0) (2026-11-08)


### Features

* **release:** publish the plugin on a plugin branch for the Claude plugin directory ([#106](https://github.com/k8s-servant/k8s-skills/issues/106)) ([7ba28cc](https://github.com/k8s-servant/k8s-skills/commit/7ba28cc823e26303900125281a8228337f8083e6)), closes [#21](https://github.com/k8s-servant/k8s-skills/issues/21)

## [0.9.0](https://github.com/k8s-servant/k8s-skills/compare/v0.8.0...v0.9.0) (2026-10-31)


### Features

* **skills:** add k8s-velero-troubleshooting and k8s-cloudnative-pg-troubleshooting ([#101](https://github.com/k8s-servant/k8s-skills/issues/101)) ([a5d0ab1](https://github.com/k8s-servant/k8s-skills/commit/a5d0ab1c23632b06de177a5aa8f540192d34e9cd)), closes [#16](https://github.com/k8s-servant/k8s-skills/issues/16)

## [0.8.0](https://github.com/k8s-servant/k8s-skills/compare/v0.7.0...v0.8.0) (2026-10-31)


### Features

* add tests/try.sh to try a scenario with your own agent ([#94](https://github.com/k8s-servant/k8s-skills/issues/94)) ([fd96723](https://github.com/k8s-servant/k8s-skills/commit/fd96723bab3536b9056caa1679b55c6b01c12121))
* turn the skill problem form into a report-a-miss form ([#95](https://github.com/k8s-servant/k8s-skills/issues/95)) ([d4c77a6](https://github.com/k8s-servant/k8s-skills/commit/d4c77a6384b1886bb3c1cc1e7f4552e2d35766c0))

## [0.7.0](https://github.com/k8s-servant/k8s-skills/compare/v0.6.1...v0.7.0) (2026-10-31)


### Features

* **skills:** add k8s-gateway-api-troubleshooting ([#90](https://github.com/k8s-servant/k8s-skills/issues/90)) ([7e95e4f](https://github.com/k8s-servant/k8s-skills/commit/7e95e4f054eaf3c3c4b7f548f4cad1a833584414))
* **skills:** add k8s-upgrade-readiness ([#91](https://github.com/k8s-servant/k8s-skills/issues/91)) ([8d9def9](https://github.com/k8s-servant/k8s-skills/commit/8d9def95be427dc9e07ac274d1109df3e3be5eee))


### Documentation

* add a skill count badge to the README ([#93](https://github.com/k8s-servant/k8s-skills/issues/93)) ([a6e35b9](https://github.com/k8s-servant/k8s-skills/commit/a6e35b968d57daddf3b5608998ea5aa94ab6dcaa))

## [0.6.1](https://github.com/k8s-servant/k8s-skills/compare/v0.6.0...v0.6.1) (2026-10-31)


### Documentation

* add Antigravity install paths to the README ([#84](https://github.com/k8s-servant/k8s-skills/issues/84)) ([fee0569](https://github.com/k8s-servant/k8s-skills/commit/fee05697aeb6bcafb7cd894aa218883047fc7cc9))

## [0.6.0](https://github.com/k8s-servant/k8s-skills/compare/v0.5.0...v0.6.0) (2026-10-29)


### Features

* add k8s-secret-guard, an optional hook that blocks Secret-reading commands ([#83](https://github.com/k8s-servant/k8s-skills/issues/83)) ([82fb6ff](https://github.com/k8s-servant/k8s-skills/commit/82fb6ffba50d06daf074ca3ba6be20b15f6fed99)), closes [#82](https://github.com/k8s-servant/k8s-skills/issues/82)


### Documentation

* add a read-only RBAC manifest for the agent ([#78](https://github.com/k8s-servant/k8s-skills/issues/78)) ([b716f77](https://github.com/k8s-servant/k8s-skills/commit/b716f7708c45a5af68cc2135783580f54e33ed61))

## [0.5.0](https://github.com/k8s-servant/k8s-skills/compare/v0.4.0...v0.5.0) (2026-10-25)


### Features

* give every Claude Code plugin its own plugin.json ([#74](https://github.com/k8s-servant/k8s-skills/issues/74)) ([304d676](https://github.com/k8s-servant/k8s-skills/commit/304d676d1c73f4175f820ce41b2794299a5c960a))
* read-only az commands and cloud scenarios for the AKS skill ([#76](https://github.com/k8s-servant/k8s-skills/issues/76)) ([6c26baa](https://github.com/k8s-servant/k8s-skills/commit/6c26baaad75067ad4852c9bc12b489b2d2a8aa43))
* **skills:** add k8s-aks-troubleshooting ([#77](https://github.com/k8s-servant/k8s-skills/issues/77)) ([122bc9d](https://github.com/k8s-servant/k8s-skills/commit/122bc9dec56a46b4861e3de891ad991fd8476cbb))
* **skills:** add k8s-api-troubleshooting ([#69](https://github.com/k8s-servant/k8s-skills/issues/69)) ([b852b9e](https://github.com/k8s-servant/k8s-skills/commit/b852b9e14736ff0c0a5072ff33f7f56c50cd3b09))
* **skills:** add k8s-autoscaling-troubleshooting ([#64](https://github.com/k8s-servant/k8s-skills/issues/64)) ([f355dae](https://github.com/k8s-servant/k8s-skills/commit/f355dae897e9f71f9ba4dd26c0feb9d7f180a319))
* **skills:** add k8s-coredns-troubleshooting ([#70](https://github.com/k8s-servant/k8s-skills/issues/70)) ([6531d71](https://github.com/k8s-servant/k8s-skills/commit/6531d7153414acdab8423cc270d39d41599527b2))
* **skills:** add k8s-envoy-troubleshooting ([#68](https://github.com/k8s-servant/k8s-skills/issues/68)) ([2ed8c84](https://github.com/k8s-servant/k8s-skills/commit/2ed8c84688102f91803b0b284bcf2bf612bc58de))
* **skills:** add k8s-fluent-bit-troubleshooting ([#66](https://github.com/k8s-servant/k8s-skills/issues/66)) ([ccfa9e2](https://github.com/k8s-servant/k8s-skills/commit/ccfa9e2dbad859e58db620eaf168317e1e564b23))
* **skills:** add k8s-loki-troubleshooting ([#65](https://github.com/k8s-servant/k8s-skills/issues/65)) ([3daa848](https://github.com/k8s-servant/k8s-skills/commit/3daa848b89b5ec125f68dce1219691ef8686af0a))
* **skills:** add k8s-opentelemetry-collector-troubleshooting ([#67](https://github.com/k8s-servant/k8s-skills/issues/67)) ([033cc6e](https://github.com/k8s-servant/k8s-skills/commit/033cc6e10f4db030f92aef28889b25932a429721))
* **skills:** add k8s-rbac-troubleshooting ([#62](https://github.com/k8s-servant/k8s-skills/issues/62)) ([3c8f538](https://github.com/k8s-servant/k8s-skills/commit/3c8f53823264e5aedf9ed76ef8cbc9c7ac3b2f5b))


### Documentation

* add a demo, quick start and trust summary to the top of the README ([#71](https://github.com/k8s-servant/k8s-skills/issues/71)) ([23b91d9](https://github.com/k8s-servant/k8s-skills/commit/23b91d9c8effe43ae3fa1ad9ba679b5c1c53a62c))
* describe the repository CI and automation ([#60](https://github.com/k8s-servant/k8s-skills/issues/60)) ([b19101b](https://github.com/k8s-servant/k8s-skills/commit/b19101be79fcd9a7a3df5d8a900d1ad2302cbb30))
* link the launch blog post from the README ([#75](https://github.com/k8s-servant/k8s-skills/issues/75)) ([2b04a92](https://github.com/k8s-servant/k8s-skills/commit/2b04a92447c24dcd0128afcaf2f8b54670a95f7d))
* recommend installing all skills and say why ([#63](https://github.com/k8s-servant/k8s-skills/issues/63)) ([7c4b90c](https://github.com/k8s-servant/k8s-skills/commit/7c4b90c8a2a20354087850211aaae51a2b21408f))
* show how each skill is verified in the README ([#59](https://github.com/k8s-servant/k8s-skills/issues/59)) ([8840a4c](https://github.com/k8s-servant/k8s-skills/commit/8840a4c73889a12e38afee7aedb3762f92edb15c))

## [0.4.0](https://github.com/k8s-servant/k8s-skills/compare/v0.3.1...v0.4.0) (2026-10-24)


### Features

* **skills:** add k8s-argocd-troubleshooting ([#47](https://github.com/k8s-servant/k8s-skills/issues/47)) ([1d1d765](https://github.com/k8s-servant/k8s-skills/commit/1d1d765704a3fe495a6b33a421fb18e8b3d1659c))
* **skills:** add k8s-cert-manager-troubleshooting ([#45](https://github.com/k8s-servant/k8s-skills/issues/45)) ([482781a](https://github.com/k8s-servant/k8s-skills/commit/482781add52c2d473f0000c30f8632c3f4293a4c))
* **skills:** add k8s-cilium-troubleshooting ([#56](https://github.com/k8s-servant/k8s-skills/issues/56)) ([3d5858f](https://github.com/k8s-servant/k8s-skills/commit/3d5858f0cbb34c0c2027bd4dc9e2a2ec8a2beefd))
* **skills:** add k8s-envoy-gateway-troubleshooting ([#58](https://github.com/k8s-servant/k8s-skills/issues/58)) ([33c1e08](https://github.com/k8s-servant/k8s-skills/commit/33c1e085243e66a48b5651207c10c7e6d249eb44))
* **skills:** add k8s-external-secrets-troubleshooting ([#53](https://github.com/k8s-servant/k8s-skills/issues/53)) ([6050d36](https://github.com/k8s-servant/k8s-skills/commit/6050d36ffd9252df8efac95ec08f5dc7eaec4b25))
* **skills:** add k8s-flux-troubleshooting ([#46](https://github.com/k8s-servant/k8s-skills/issues/46)) ([6d10670](https://github.com/k8s-servant/k8s-skills/commit/6d10670a3ff6e95fd2d4c92b741744b78a2a670c))
* **skills:** add k8s-gatekeeper-troubleshooting ([#51](https://github.com/k8s-servant/k8s-skills/issues/51)) ([4faf836](https://github.com/k8s-servant/k8s-skills/commit/4faf8366b5e30a0162b03cfc5d186bed5173950f))
* **skills:** add k8s-grafana-troubleshooting ([#55](https://github.com/k8s-servant/k8s-skills/issues/55)) ([161b979](https://github.com/k8s-servant/k8s-skills/commit/161b979bb1da9efe8aa7be81b920e391aa880b64))
* **skills:** add k8s-helm-troubleshooting ([#49](https://github.com/k8s-servant/k8s-skills/issues/49)) ([02a7975](https://github.com/k8s-servant/k8s-skills/commit/02a7975f7e875c01ca54d92e635282cde4fb011e))
* **skills:** add k8s-istio-troubleshooting ([#57](https://github.com/k8s-servant/k8s-skills/issues/57)) ([e10d863](https://github.com/k8s-servant/k8s-skills/commit/e10d8632803fd3f0070bb09374f08430a125e661))
* **skills:** add k8s-kyverno-troubleshooting ([#50](https://github.com/k8s-servant/k8s-skills/issues/50)) ([976c038](https://github.com/k8s-servant/k8s-skills/commit/976c038ff523b325e557d44c4f9d8e4ff636b9d2))
* **skills:** add k8s-prometheus-troubleshooting ([#54](https://github.com/k8s-servant/k8s-skills/issues/54)) ([b2bfbd1](https://github.com/k8s-servant/k8s-skills/commit/b2bfbd123ab35bc53f6b867e2638c7ac3390a695))


### Bug fixes

* **skillcheck:** report unreadable files instead of crashing ([#42](https://github.com/k8s-servant/k8s-skills/issues/42)) ([dfeaa5a](https://github.com/k8s-servant/k8s-skills/commit/dfeaa5a6a63e27c69ff2f9eb2b7bac9d1738c7e8))
* **tests:** never write admin credentials to the agent kubeconfig ([#41](https://github.com/k8s-servant/k8s-skills/issues/41)) ([f8062ba](https://github.com/k8s-servant/k8s-skills/commit/f8062ba35fc6df50c77b4c58ad14ea6ae6f4d222))


### Documentation

* plan the ecosystem skills ([#44](https://github.com/k8s-servant/k8s-skills/issues/44)) ([0054a27](https://github.com/k8s-servant/k8s-skills/commit/0054a27bf46d076293023a2ab067133d4f89cf2b))

## [0.3.1](https://github.com/k8s-servant/k8s-skills/compare/v0.3.0...v0.3.1) (2026-10-24)


### Documentation

* lead the install guide with the skills CLI and a plain copy ([#38](https://github.com/k8s-servant/k8s-skills/issues/38)) ([c52e64d](https://github.com/k8s-servant/k8s-skills/commit/c52e64d8242e568f2217ed3ba7fdb8d8be0b8956))
* make copying to the home directory the main manual install ([#40](https://github.com/k8s-servant/k8s-skills/issues/40)) ([0993d02](https://github.com/k8s-servant/k8s-skills/commit/0993d0238940a851ba66dcb166b99fee64129449))

## [0.3.0](https://github.com/k8s-servant/k8s-skills/compare/v0.2.0...v0.3.0) (2026-10-24)


### Features

* **skills:** add k8s-network-troubleshooting ([#36](https://github.com/k8s-servant/k8s-skills/issues/36)) ([a308a4e](https://github.com/k8s-servant/k8s-skills/commit/a308a4e7d41de06ba83841074e9c71cfb061e9d6))
* **skills:** add k8s-node-troubleshooting ([#33](https://github.com/k8s-servant/k8s-skills/issues/33)) ([e4fd766](https://github.com/k8s-servant/k8s-skills/commit/e4fd766baf103f2aa15401514783ce4944506e45))
* **skills:** add k8s-storage-troubleshooting ([#37](https://github.com/k8s-servant/k8s-skills/issues/37)) ([ade187f](https://github.com/k8s-servant/k8s-skills/commit/ade187f5aaffa17ed23a28fc194f63142125adea))

## [0.2.0](https://github.com/k8s-servant/k8s-skills/compare/v0.1.1...v0.2.0) (2026-10-24)


### ⚠ BREAKING CHANGES

* read first, ask before changing ([#26](https://github.com/k8s-servant/k8s-skills/issues/26))

### Features

* read first, ask before changing ([#26](https://github.com/k8s-servant/k8s-skills/issues/26)) ([7d7fc79](https://github.com/k8s-servant/k8s-skills/commit/7d7fc79c640de8d387a29f0d59212e633a746277))
* **skills:** add k8s-triage ([#30](https://github.com/k8s-servant/k8s-skills/issues/30)) ([4db5b4f](https://github.com/k8s-servant/k8s-skills/commit/4db5b4fa0c87f808de5e571f0e2efd1879068005))
* **skills:** ask before running k8s-workload-troubleshooting fixes ([#32](https://github.com/k8s-servant/k8s-skills/issues/32)) ([55dfb7a](https://github.com/k8s-servant/k8s-skills/commit/55dfb7a53daa0ce3ce99ce37d1d6c9f36060bb55))

## [0.1.1](https://github.com/k8s-servant/k8s-skills/compare/v0.1.0...v0.1.1) (2026-10-23)


### Documentation

* mark the install paths verified against v0.1.0 ([#20](https://github.com/k8s-servant/k8s-skills/issues/20)) ([85f7678](https://github.com/k8s-servant/k8s-skills/commit/85f7678f598e29cdeff709bb144f89852673268c))

## 0.1.0 (2026-10-23)


### Features

* **check:** check skill structure and scenarios ([8be464d](https://github.com/k8s-servant/k8s-skills/commit/8be464d367958954962e1d9f71a795ec0f807487))
* **check:** enforce the read-only command allow-list ([5e9b627](https://github.com/k8s-servant/k8s-skills/commit/5e9b627aa613eb2b368d145a9e8418f6bf6b2ea9))
* **check:** validate skill frontmatter ([7c860b8](https://github.com/k8s-servant/k8s-skills/commit/7c860b873d7bb02822974acec568ba0102e6fb2e))
* generate install manifests for Claude Code and Gemini CLI ([590ea82](https://github.com/k8s-servant/k8s-skills/commit/590ea820ee95a932ab944e8a72250e78e04f2726))
* **skills:** add k8s-workload-troubleshooting ([3af884d](https://github.com/k8s-servant/k8s-skills/commit/3af884d20bd5a0eec75c52e257ad615668cfa240))


### Bug fixes

* add a marketplace description ([e97ff8f](https://github.com/k8s-servant/k8s-skills/commit/e97ff8f7506ca50753423da88af879fb118b1256))
* **check:** close allow-list bypasses found in review ([275bedf](https://github.com/k8s-servant/k8s-skills/commit/275bedfbc0374a3f85f87bcf293e9731aee843d6))
* **check:** close fence, continuation and fix-block bypasses ([a4a06f7](https://github.com/k8s-servant/k8s-skills/commit/a4a06f7a03a0a32db8ff98a4aa83c6e5df6ff8ba))
* **check:** link-check nested references ([05886b2](https://github.com/k8s-servant/k8s-skills/commit/05886b2b4a031ac5ec428a4bbd4c903cbee7990e))
* **check:** reject blocking and file-reading kubectl flags ([a3049df](https://github.com/k8s-servant/k8s-skills/commit/a3049dfb09ba1fca28c42aa125c4c897e79ec9c4))
* **check:** report hidden skill folders and test folders without a skill ([3b0f755](https://github.com/k8s-servant/k8s-skills/commit/3b0f755da1659c8d45d5a12e08ba5f285a43f2b1))
* **check:** stop flagging prose mentions of kubectl ([ecf5bf3](https://github.com/k8s-servant/k8s-skills/commit/ecf5bf3fdc0f3efbaead1bf11f10dfc0e492b87e))
* **ci:** install dependencies before packaging release zips ([a5aedd6](https://github.com/k8s-servant/k8s-skills/commit/a5aedd67e8e7813641d79e4acbb43f79bc56e414))
* **package:** leave dotfiles and __pycache__ out of release zips ([635badc](https://github.com/k8s-servant/k8s-skills/commit/635badc0f995b7e06061a922d24b00df1beb3915))
* report broken skills instead of crashing in manifests ([a294ac8](https://github.com/k8s-servant/k8s-skills/commit/a294ac81655782b024fe9bf8e423c779dd38a3da))
* **skills:** read the real progress deadline and tidy workload scenarios ([1681ffe](https://github.com/k8s-servant/k8s-skills/commit/1681ffeedf97cf282faa2d402c7853e40908a781))


### Documentation

* add README, contributing guide and agent guidance ([5a5bb12](https://github.com/k8s-servant/k8s-skills/commit/5a5bb12b1afd0383a9a249295743d64bf6986b59))
* bring the design in line with what shipped ([c102e2a](https://github.com/k8s-servant/k8s-skills/commit/c102e2afc9443291a81b633918f299a605abfde7))
* **ci:** drop the promise of on-demand reviews for fork PRs ([b31b3e9](https://github.com/k8s-servant/k8s-skills/commit/b31b3e9042dfd4d22b69d6ba109863419c872986))
* flag unverified install paths, explain ca.crt and rename the templates ([8431aee](https://github.com/k8s-servant/k8s-skills/commit/8431aeea70795ce8196fd69a8cca82bf21f62d65))
* leave agent permissions to the user and point to RBAC ([b9d95e7](https://github.com/k8s-servant/k8s-skills/commit/b9d95e7b33611fd714514df991131ae54dcb643c))
