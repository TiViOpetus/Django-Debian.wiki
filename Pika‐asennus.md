# Tiivistetyt asennusohjeet
Jos palvelinta ollaan asentamassa aimmin luotuun virtuaalikoneeseen, asennus voidaan tehdä tämän tiivistetyn ohjeen mukaisesti. Ohjeessa ne tehdään `sudo`-komennon avulla

## Käyttäjän luominen
Tehdään ensimmäisestä käyttäjästä `sudoers`-ryhmän jäsen. Jos olet kirjautunut pääkäyttötunnuksella (`root`) voit tehdä luonnin suoraan. Jos olet tavallisena käyttäjänä, vaihda pääkäyttäjäksi ensin. Korvaa `mikav` käyttämälläsi tunnuksella.

```shell
su -l
```

```shell
usermod -aG sudo mikav
```

Käynnistä kone uudelleen ja kirjaudu ensimmäisen käyttäjän tunnuksella.

## Tarvittavien pakettien asennus
```shell
sudo apt-get install postgres postgres-contrib
```

```shell
sudo apt-get install nginx
```

```shell
sudo apt install git
```

```shell
sudo apt install
```
## Tietokannan luonti

## Repositorion kloonaus

## Virtuaaliympäristön luonti

## Migraatio

## Staattiset elementit

## Gunicorn-asennus

## Palveluiden automaattinen käynnistys

# NGINX-konfiguraatio

