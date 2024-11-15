I am pleased to announce the latest maintenance release of Corosync
3.1.9 is available immediately from the GitHub release section at https://github.com/corosync/corosync/releases or our website at
http://build.clusterlabs.org/corosync/releases/.

This release contains mostly smaller bugfixes and improvements.

Worth noting is fix of timestamp type (uin64) so token warning and statistics are now correct if
node uptime is larger than 49.71 days. Also stats.srp.orf_token_tx now counts all transmitted tokens,
not only initial one. Please let us know if your deployment was dependent on old behavior so we might
consider adding new statistics variable with number of initiated tokens.

Complete changelog for 3.1.9:

    Alexander Aring (1):
          main: support lock pid file arg

    Christine Caulfield (7):
          Fix up the library .versions files
          Report crypto errors back to cfg reload
          rust: Improve Rust bindings
          rust: tests return errors and don't hang
          rust: fix clippy warning in rust 1.81
          totemsrp: Fix orf_token stats
          rust: Update to latest standards

    Ferenc Wágner (1):
          Move corosync-notifyd policy file into $(datadir)/dbus-1/system.d

    Jan Friesse (11):
          License: Fix year (mainly to fix rust building)
          configure: Fix building of rust for release
          totem: Fix reference links
          man: Improve quorum provider formatting
          man: fix a typo in cpg_model_initialize
          cfg: Free new_config interfaces on failure
          icmap: Free memory if qb_map_notify_add fails
          coroparse: Free kv_item key and value on failure
          stats: Store token rx and tx timestamps as 64-bit
          totem: Use proper timestamp type for token warning
          totem: Use uint64_t type and QB_TIME_NS_IN_MSEC

    xin liang (1):
          man: corosync.conf: Multi improvements

Upgrade is highly recommended.

Thanks/congratulations to all people that contributed to achieve this great milestone. 
