```ruby

file = "nx_switch_running_config.txt"

nxos_parser = ConfigParser(method="file", content=file, platform="nxos")

vlan_info_obj = nxos_parser.nxos_get_vlan_info()
rp_obj = nxos_parser.nxos_get_routing_protocol()
vlan_obj = nxos_parser.nxos_get_vlan()
l3_int = nxos_parser.nxos_get_l3_int()

```

```ruby
rp_obj.vrf = "grn200"
print(rp_obj.vrf.neighbor)

vlan_info_obj.vlan = "3609"
print(vlan_info_obj.vlan)
```