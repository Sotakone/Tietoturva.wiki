# Suunnitelma testiverkosta
Palomuuria ja konfiguraatioita testataan verkossa joka on kuvattu alla:

![Verkoreunapalomuuri](https://github.com/Sotakone/Tietoturva/blob/master/Docs/Verkonreunapalomuuri.png)

## Palomuurin verkkoliitynnät

![Palomuurin verkkoliitynnät](https://github.com/Sotakone/Tietoturva/blob/master/Docs/Pics/Verkonreunapalomuuri-Palomuuri.png)

## CentOS8-palomuurin asetukset
Käyttöjärjestelmä CentOS 8.2
Luodut tunnukset:
----
|Tunnus | Salasana |
|---|---|
root | Q2werty
miikka | Q2werty

### Palomuurin graafinen käyttöliittymä
Koneeseen asennettiin `firewall-config`-GUI komennolla `yum install firewall-config`


### Määritellyt säännöt


```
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

`rich rules`-säännössä kielletään public-verkosta liikenne intranet-osoitteista. Lisäksi olisi hyvä kietää liikenne muistakin erikoiskäyttöön varatuista IP-osoitteista eli ns. bogon-verkoista.

### Reitityksen toteutus

Reititys totetutetaan luomalla sallivat säännöt verkkokorttien välille. Esim. reititys sisäverkosta DMZ-verkkoon määritellään seuraavasti:

`firewall-cmd --permanent --direct --add-rule ipv4 filter FORWARD 0 -i ens37 -o ens38 -j ACCEPT`

## OPNsense-palomuuri

OPNsense on FreeBSD-käyttöjärjestelmän päälle rakennettu palomuuri. Se voidaan asentaa useammalle laitealustalle tai käyttää sitä pilvipalveluiden suojaamiseen. Ratkaisu toimii myös virtualisoituna.

OPNSense-palomuurin verkko-asetukset ilmenevät seuraavasta kaaviosta:
![OPNSensen verkko-kaavio](https://github.com/Sotakone/Tietoturva/blob/master/Docs/Pics/OPNsenseVerkot.png)