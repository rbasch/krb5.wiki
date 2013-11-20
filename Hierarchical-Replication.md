Three patches are involved:
: https://github.com/rbasch/krb5/commit/33bb7a9cb79b31f227bbd863ddc4aec639285a03
: https://github.com/rbasch/krb5/commit/22bbe9461e354399c8e1e8924be7596ad0520eaa
: https://github.com/rbasch/krb5/commit/e976d70e2a682f8ba081cc8f6aaf5d6ed9123bb1

The first two implement the core logic to support preserving incremental updates in the slave copy of the ulog (which allows for a slave to be promoted as a master and allow other slaves to continue sync'ing without having to do a full resync provided they aren't "more current" than the newly promoted master).
- While replaying log events (ulog_replay), also commit the entry into the local ulog.
- When restoring an iprop dump, set first_sno = last_sno = dump header.
- Allow the ulog header to have first_sno one below the first "update" in the ulog.
- When checking whether a dump should be created for a downstream slave, compare against the ulog, including first_sno (which may only exist in the ulog header).

The last of the 3 patches above implements the ability for a kpropd to poll an alternate server (aside from the kadmin master) from which to receive updates. Slaves may start kadmind with -proponly to only enable the iprop replication service. kpropd may be invoked with -A to specify an alternate "admin server" to poll. With these extensions to kadmind & kpropd, it is possible to implement a tree-based hierarchical replication topology, which may benefit sites where Kerberos servers are separated by various WANs, such as multinational organizations where multiple KDCs may exist in different geographical regions, but wish to reduce WAN replication or contention against a single master kadmin server. The ability to implement a tree-based topology also increases the potential fan-out of KDCs for large organizations requiring several dozen KDCs (as opposed to potentially causing lock contention against a single master KDC).