---

copyright:
  years: 2026
lastupdated: "2026-12-30"

keywords: nat, working, gateways, nodes

subcollection: vfsa

---

{{site.data.keyword.attribute-definition-list}}

# Configuring sNAT on IBM Cloud Virtual FortiGate Security Appliance
{: #working-with-snat}
{: help}
{: support}

Learn how to configure Source NAT (sNAT) on {{site.data.keyword.vfsa_full}} to enable private nodes routed behind the gateway to communicate with the outside world.
{: shortdesc}

![Sample topology](images/Sample-Topology-SNAT.png "Sample topology"){: caption="Sample topology" caption-side="bottom"}


```sh
# sNAT configuration example

#enable central-nat
config system settings
    set central-nat enable
end

#set up sNAT
config firewall central-snat-map
    edit 1
        set srcintf "VLAN_1"
        set dstintf "agg1"
        set orig-addr "all"
        set dst-addr "all"
    next
end

#set up firewall to specify allowed service
config firewall policy
    edit 10
        set srcintf "VLAN_1"
        set dstintf "agg1"
        set action accept
        set srcaddr "all"
        set dstaddr "all"
        set schedule "always"
        set service "PING" "HTTPS"
    next
end
```

To configure NAT for the {{site.data.keyword.vfsa_full}}, refer to this [configuration guide](https://docs.fortinet.com/document/fortigate/7.4.3/administration-guide/421028/central-snat){: external} on the Fortinet website.
