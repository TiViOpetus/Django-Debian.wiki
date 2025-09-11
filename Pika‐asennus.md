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

Asenna tarvittavat kirjastot:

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
sudo apt install python3-pip
```

```shell
apt install python3-venv
```
## Tietokannan luonti

Aseta `postgres`-käyttäjän salasana:
```shell
sudo passwd postgres
```
Vaihda käyttäjäksi `postgres`
```shell
sudo su postgres
```

Käynnistä SQL-tulkki:
```shell
psql
```
Luo tietokanta `varasto` ja käyttäjä `stockuser` sekä  määrittele käyttöoikeudet:
```sql
CREATE USER stockuser WITH PASSWORD 'Q2werty7';
CREATE DATABASE varasto;
ALTER DATABASE varasto OWNER TO stockuser;
GRANT ALL PRIVILEGES ON DATABASE varasto TO postgres;
```

Poistu tulkista ja palaa takaisin ensimmäiseksi käyttäjäksi:
```shell
\q
exit
exit
```
## Repositorion kloonaus

Varmista, että olet ensimmäisenä käyttäjänä (`mikav`) kotihakemistossa.

Koloonaa **Githubista** sovelluksen repositorio:
```shell
git clone https://github.com/dildorababaerova/varasto
```

Siirry `varasto`-hakemistoon:
```shell
cd varasto
```

## Virtuaaliympäristön luonti
Luo Python-virtuaaliympäristö:
```shell
python3 -m venv .venv
```
Aktivoi virtuaaliympäristö:
```shell
source .venv/bin/activate
```
## Django
Asenna Django:
```shell

## Staattiset elementit

## Gunicorn-asennus

## Palveluiden automaattinen käynnistys

# NGINX-konfiguraatio

