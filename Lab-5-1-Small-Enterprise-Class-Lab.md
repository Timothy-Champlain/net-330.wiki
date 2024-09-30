## Configuration


## Summary


## Problems and Troubleshooting
VLAN1 is down on the core switch, working on a solution. SOLUTION: On the distribution switch, run the following: `enable` `config t` `interface vlan 1` `no shutdown`