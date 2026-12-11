## Option A: UF asks the CM (indexer discovery)

**Pros**
1. **The peer list updates itself.** The forwarder automatically gets the updated list of peers from the manager node.
2. **No UF changes when peers change.** Nice thing is that you don't have to update your forwarder app every time you add / remove and indexer - Peers add themselves into the pool
3. **Weighted load balancing.** Data can be balanced based on that peer's relative disk capacity. That helps when peers have different disk sizes.
4. **Site awareness.** In a multisite cluster, the manager node transmits a list of all peer nodes for that site only.

**Cons**
1. **The secret is on every UF.** Its value must be the same for all forwarders and the manager node. One compromised host exposes it, and rotating it means touching every UF.
2. **cm01 becomes a dependency.** If the manager node goes down, the forwarders will rely on their most recent list of available peer nodes. However, the list does not persist through a forwarder restart. In practice: if a forwarder restarts while the manager is down, it will not have a list of peer nodes and will not be able to forward data, resulting in potential data loss.
3. **Patch-day risk.** If cm01 and the UFs reboot in the same patch window, UFs come back with no peer list and lose data until cm01 is up.
4. **Every host needs access to cm01's management port (8089).** That widens the attack surface on the CM. You have to allow the forwarders to talk to the clustermaster, which could introduce load on a busy CM
5. **Only one receiving port per peer.** When using indexer discovery, each peer node can have only a single configured receiving port. This is fine for you, but it's a constraint.
6. **More to secure and troubleshoot:** a second key, extra TLS trust from UFs to the CM on 8089, and a second flow to debug when data stops.

## Option B: static list of 3 peers

**Pros**
1. No cluster secret on any UF.
2. No dependency on cm01. UFs keep forwarding while cm01 is down or being patched.
3. The only flow is UF to the peers on 9998, and 8089 on cm01 stays limited to Splunk nodes.
4. Easy to audit: outputs.conf shows exactly where data goes.
5. Ansible already manages outputs.conf, so a peer change is one variable.

**Cons**
1. Adding or replacing a peer means an Ansible push to all UFs.
2. No weighting by disk size. That doesn't matter here because the peers are identical.
3. A removed peer stays in the list until you update it. The UF skips it but logs connection errors.
4. No site awareness. That doesn't matter here because you're single site.

## Verdict

**Static list.** Option A's benefits (automatic updates, weighting, sites) matter for large clusters that change often, have uneven disks or span several sites, and you have none of those. Its costs (secret sprawl, dependency on cm01, data loss when UFs restart while cm01 is down, a wider attack surface) apply to you in full.

**Links:**
- https://docs.splunk.com/Documentation/Splunk/latest/Indexer/indexerdiscovery
- https://docs.splunk.com/Documentation/Splunk/latest/Indexer/useforwarders
- https://help.splunk.com/en/splunk-enterprise/administer/manage-indexers-and-indexer-clusters/10.4/get-data-into-the-indexer-cluster/use-indexer-discovery-to-connect-forwarders-to-peer-nodes
