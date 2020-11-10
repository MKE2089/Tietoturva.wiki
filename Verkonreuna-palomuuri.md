#Suunnitelma testiverkosta

Palomuuria ja konfiguraatiota testataaan
![](https://github.com/MKE2089/Tietoturva/blob/master/verkonraunapalomuuri.png)

## Palomuurin verkkoliitynnät


## Centos8-palomuuriasetukset
Käyttöjärjestelmä Centos 8
| Tunnus | Salasana |
|---|---|
root | Q2werty
markomuuro | Q2werty

### Palomuurin graafinen käyttöliittymä
Koneeseen asennettiin firewall-config GUI komennolla 

```
yum install firewall-config
```

### Määritellyt säännnöt

```
public
  target: default
  icmp-block-inversion: no
  interfaces: 
  sources: 
  services: cockpit dhcpv6-client ssh
  ports: 
  protocols: 
  masquerade: no
  forward-ports: 
  source-ports: 
  icmp-blocks: 
  rich rules: 
	rule family="ipv4" source address="192.168.0.0/16" drop
	rule family="ipv4" source address="172.16.0.0/12" drop
	rule family="ipv4" source address="10.0.0.0/8" drop
```