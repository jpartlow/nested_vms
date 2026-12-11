# Changelog

## 1.5.0 (2026-12-10)

* Downgrade qemu-efi-aarch64 for older arm64 guests on u2604
* Update refs for discussion of arm64 kvm support in gha
* Drop debian-11 support
* Echo final inventory.json pretty printed
* Provide kvm_automation_tooling ref as an input (kat_ref)
* Bump actions/checkout from 6 to 7

## 1.4.0 (2026-06-10)

* Provide for arm64 vms using kvm_automation_tooling 2.8
* (maint) Bump to using Ruby 3.4

## 1.3.0 (2026-05-04)

* Bump actions/checkout dependency to v6.
* Add Alma/Rocky el10 variants to test matrix.
* Drop Debian 10 (eol) from test matrix.

## 1.2.0 (2025-07-08)

* Clean up outdated comments in test workflow
* Validate cluster/network settings in gha
* Display standup_cluster_params.json after creation
* Parameterize the ssh key name
* Parameterize vm domain name
* Parameterize cluster_id
* Add a systemd/resolved.conf.d entry for cluster domain
  which allows dns resolution from the host for the 'vm'
  domain used by the cluster.

## 1.1.0 (2025-06-12)

* Pin to kvm_automation_tooling@v2.
* Fixed the debug flag. A false value should now run Bolt without
  --stream.
* Adds a checkout parameter to the action which can be set false
  to use the kvm_automation_tooling provided by the calling workflow.
  Intended primarily for internal development testing.

## 1.0.0 (2025-05-29)

* Initial v1 release of action extracted from kvm_automation_tooling
  module.
