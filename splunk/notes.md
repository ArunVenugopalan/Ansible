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


# TLS using UF

Here's the full set for TLS on 9997 with mTLS, by host.

```ini
############################################################
# 0. CERTS (every Splunk host): IPA cert via certmonger
############################################################
# ipa-getcert request \
#   -f <d>/host.crt -k <d>/host.key \
#   -K host/$(hostname -f) -D $(hostname -f) \
#   -C /usr/local/sbin/splunk-tls-bundle
#
# The hook writes:
#   <d>/host.pem = host.crt + host.key (cert first, then key)
#   <d>/ca.pem   = copy of /etc/ipa/ca.crt
#
# <d> = /opt/splunk/etc/auth/ipa           (idx, sh01, cm01, mc01)
#       /opt/splunkforwarder/etc/auth/ipa  (UFs)

############################################################
# 1. PEERS (idx01-03): receive TLS only
############################################################
# cm01: etc/manager-apps/org_s2s_tls/local/inputs.conf
#   (push with: splunk apply cluster-bundle)
[splunktcp-ssl:9997]
disabled = 0

[SSL]
serverCert = /opt/splunk/etc/auth/ipa/host.pem
requireClientCert = true
sslVersions = tls1.2,tls1.3

# each peer: etc/apps/org_idxc_peer/local/server.conf (Ansible)
[sslConfig]
sslRootCAPath = /opt/splunk/etc/auth/ipa/ca.pem

############################################################
# 2. UFs: send TLS with own cert
############################################################
# etc/apps/org_uf_outputs/local/outputs.conf
[tcpout]
defaultGroup = idx

[tcpout:idx]
server = idx01.org.internal:9997,idx02.org.internal:9997,idx03.org.internal:9997
clientCert = /opt/splunkforwarder/etc/auth/ipa/host.pem
sslVerifyServerCert = true
sslVerifyServerName = true
useACK = true

# etc/apps/org_uf_outputs/local/server.conf
[sslConfig]
sslRootCAPath = /opt/splunkforwarder/etc/auth/ipa/ca.pem

############################################################
# 3. sh01, cm01, mc01: forward internal logs over TLS
############################################################
# etc/apps/org_forward_internal/local/outputs.conf
[indexAndForward]
index = false

[tcpout]
defaultGroup = idx
forwardedindex.filter.disable = true
indexAndForward = false

[tcpout:idx]
server = idx01.org.internal:9997,idx02.org.internal:9997,idx03.org.internal:9997
clientCert = /opt/splunk/etc/auth/ipa/host.pem
sslVerifyServerCert = true
sslVerifyServerName = true
useACK = true

# etc/apps/org_forward_internal/local/server.conf
[sslConfig]
sslRootCAPath = /opt/splunk/etc/auth/ipa/ca.pem

############################################################
# 4. FIREWALL
############################################################
# idx01-03 firewalld: allow 9997/tcp only (no plaintext listener exists)
# Palo Alto: all UF subnets + sh01/cm01/mc01 -> idx01-03 tcp/9997

############################################################
# 5. VERIFY
############################################################
# From a UF:
#   openssl s_client -connect idx01.org.internal:9997 \
#     -cert <d>/host.crt -key <d>/host.key \
#     -CAfile /etc/ipa/ca.crt -brief
#
# In Splunk:
#   index=_internal source=*metrics.log group=tcpin_connections
#   | stats count by hostname connectionType
#   -> every sender should show connectionType=cookedSSL
```

**Notes**
- The `[SSL]` stanza on the peers applies to every `splunktcp-ssl` input, so you only need it once.
- `requireClientCert = true` is what makes this mTLS. Without it, the peers would accept any sender.
- Restart after changes. The bundle push restarts the peers if needed; the UFs, sh01, cm01 and mc01 need a restart (your existing handler covers it).






**Links:**
- https://docs.splunk.com/Documentation/Splunk/latest/Indexer/indexerdiscovery
- https://docs.splunk.com/Documentation/Splunk/latest/Indexer/useforwarders
- https://help.splunk.com/en/splunk-enterprise/administer/manage-indexers-and-indexer-clusters/10.4/get-data-into-the-indexer-cluster/use-indexer-discovery-to-connect-forwarders-to-peer-nodes
