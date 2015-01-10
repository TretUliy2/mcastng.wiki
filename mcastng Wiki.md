Sample config below: 

`[global]`<br>
`basename = hub`<br>
`mifsrc = 192.168.22.33`<br>
`[servers]`<br>
`vlan9@239.125.10.3:1234	0.0.0.0:9100`<br>
`239.125.10.10:1234 0.0.0.0:9102  # Will use mifsrc to determin where to send igmp join message`<br>