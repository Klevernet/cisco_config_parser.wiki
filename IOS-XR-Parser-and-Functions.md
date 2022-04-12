```ruby

file = "switch01_running_config.txt"

ios_parser = ConfigParser(method="file", content=file)

access_port = ios_parser.ios_get_switchport(mode="access")
trunk_port = ios_parser.ios_get_switchport(mode="trunk")
routed_ports = ios_parser.ios_get_routed_port()
svi_interface = ios_parser.ios_get_svi_objects()

```