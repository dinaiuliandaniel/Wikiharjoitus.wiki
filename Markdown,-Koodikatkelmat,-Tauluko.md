# Markdown-kieli
**Markdown** on sivunkuvauskieli, jolla tuotetaan erilaisia dokumentteja. Useimmat nykyaikaiset Web-palvelimet tukevat **html**:n lisäksi myös `.md`-tietostoja

## Koodikatkelmat
Koodikatkelmille eli snippeteille on oma merkintä, jota ei löydy painikkeista. Se tehdään kolmella `-merkillä.

```python
kaverit = "Matti Majia Juho"
kaverit2 = kaverit.split(" ")
for kaveri in kaverit2:
    print("Tervehdys " + kaveri) #tehtävä 3

nimi = input("anna nimi muodossa Etunimi Sukunimi = ")
email = ""
for kirjain in nimi:
    if kirjain == "Ä":
        kirjain = "A"
    elif kirjain == "Ö":
        kirjain = "O"
    email += kirjain
email = email.lower().replace(" ",".") + "@domain.fi"
print(email) #tehtävä 4

onko_at_merkki = False
for kirjain in email:
    if kirjain == "@":
        onko_at_merkki = True
        break
if onko_at_merkki:
    print("Sähköpostiosoite on hyväksyttävässä muodossa.")
else:
    print("Sähköpostiosoite ei ole hyväksyttävässä muodossa.") #tehtävä 5

```

## Taulukot
Taulukot luodaan pystyviivojen `|` tai tavuviivojen `-` avulla. Seuraavassa esimerkissä on kolmen sarakkeen taulukko:


| Englanti | Suomi | Käyttötarkoitus |
|---|---|---|
Shift | Vaihto | Iso kirjain tai näppäinhatun ylempi merkki


![image](https://github.com/user-attachments/assets/356611c7-9685-4467-a48d-59751341ffb6)

Backspace | Askelpalautin | Poistaa kirjaimen kursorin vasemmalta puolelta | Poistaa kirjaimen kursorin oikealta puolelta.
Delete | Korjausnäppäin | Poistaa kirjaimen kursorin oikealta puolelta
Space(bar) | Välilyönti | Tyhjä väli tai pelkkä aksenttimerkki
Tabulator (tab) | Sarkausnäppäin (sarkain) | Tyhjää, esim. 4 väliä
Tilde | Tilde, nasaali, liudentuma | `~`-merkki
Upper mark | Hattu | `^`-merkki
Back tick | Accent grav | ```-merkki  Markdown koodin: alku ja loppu
Tick | Accent equ | `´`-merkki
Slash | Kauttaviiva | `/`-merkki
Back slash | Kenoviiva | `\`-merkki

### Harjoitus1
Selvitä, minkä nimisiä ovat erilaiset sulkeet (bracket) ja tee niistä taulukko, johon tulee 3 saraketta: Nimi suomeksi, Nimi englanniksi ja Symboli ja näppäinkomento.

| Suomi | Englanti | Symboli sekä näppäinkomento | 
|---|---|---|
kaarisulkeet | arch brackets | `()`   `VAIHTO` + `8` ja `VAIHTO` + `9` 
hakasulkeet | square brackets | `[]`  `ALT GR` + `8` ja `ALT GR` + `9`
aaltosulkeet | braces | `{}`  `ALT GR` + `7` ja `ALT GR` + `0`
kulmasulkeet | angle brackets | `〈 〉`  `<` ja `SHIFT` + `>` 

> ⚠️ Githubin markdown ei tue ylä ja alaindeksejä normaalilla tavalla, vaan joudumme käyttämään **html**-tageja niiden tekemiseen.

## Ala- ja yläindeksit 
Indeksiin tulevat kirjaimet ja numerot vaativat html-tagien käyttämistä. Yläindeksi (superscript)saadaan aikaiseksi `<sup> indeksi </sup>`. Alanindeksi (subscript) taas tehdään `<sub> indeksi </sub> merkinnällä.`

Esimerkiksi neliömetri on m<sup>2</sup> tai veden kemiallinen kaava H<sub>2</sub>0
