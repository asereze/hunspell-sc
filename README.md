# hunspell-sc

Sardinian spelling dictionary for [Hunspell](https://hunspell.github.io),
in the LSC standard (*Limba Sarda Comuna*).

It is the dictionary of **CROS – Curretore Regionale Ortogràficu Sardu** 2.0,
the spell checker of the Autonomous Region of Sardinia, with corrections
(version 2.0.2).

*[In sardu prus in bassu.](#in-sardu)*

## Files

| File | Contents |
|---|---|
| `sc_IT.dic` | 42,899 entries: words, affix flags and part of speech |
| `sc_IT.aff` | 26 affix classes with 1,060 rules: plurals, feminine forms, diminutives, verb conjugations, enclitic pronouns |
| `LICENSE` | GNU Affero General Public License, version 3 |

Both files are UTF-8. The hyphenation patterns and the thesaurus of CROS are
not here: on Ubuntu they come with the `hyphen-sc` and `mythes-sc` packages
(see below).

## Changes from CROS 2.0

- `sc_IT.aff`: verb endings were marked as derivational suffixes (`ds:`)
  instead of inflectional ones (`is:`), and tense and person were free text
  outside the field. Stemming gave wrong base forms (*faeddat* gave
  *faeddaiant* instead of *faeddare*), so the LibreOffice thesaurus did not
  work with conjugated verbs. Now the rules read like
  `SFX g are at/Y are is:indicativu_presente_3ps`. Spelling and suggestions
  do not change.
- `sc_IT.dic`: added *illudriare* (with *illùdrio*) and *illudriadu*., to fix the fact that a version of the word was present as a synonym but not in the dictionary. 

## Use

Hunspell, from the folder of the files:

```sh
hunspell -d ./sc_IT text.txt
```

Other programs that use Hunspell dictionaries (LibreOffice, Firefox,
enchant…) need the two files in their dictionary folder. On Ubuntu, the
packages of the PPA install them where all programs find them, together with
hyphenation and thesaurus:

```sh
sudo add-apt-repository ppa:aplicatzionesinsardu/hunspell-sc
sudo apt install hunspell-sc hyphen-sc mythes-sc
```

## Adding or correcting words

Each line of `sc_IT.dic` is a word, then after the slash the flags of the
endings it takes, then its part of speech: `cantare/g po:verbu`. The simplest
way to choose the flags is to copy them from a word that is inflected in the
same way. To check the forms of a new word:

```sh
echo "cantare cantat cantende" | hunspell -d ./sc_IT -l
```

The command prints the forms that are not accepted, so no output means they
are all right.

Please report missing or wrong words in the [issues](../../issues).

## Authors and license

The original version of CROS was developed by Mario Puddu (language expert),
Francesco Cheratzu (requirements and management) and Narciso Caddeo
(implementation). Copyright of the data, as stated in the files:

- 2009–2013 Regione Autònoma de sa Sardigna
- 2000–2013 Condaghes S.r.l.
- 2000–2013 Mario Puddu
- 2000–2010 Francesco Cheratzu
- 2009–2013 Massimo Cireddu
- 2009–2013 Gianni Muroni
- 2009–2010 Nanni Falconi
- 2009–2010 Roberto Bolognesi
- 2026 Aplicatziones in Sardu (corrections)

License: GNU Affero General Public License, version 3 or (at your option) any
later version, as stated in the headers of both files; the full text is in
`LICENSE`. The headers also ask to keep the authors' names in any modified
version.

Original CROS 2.0:
[extensions.openoffice.org](https://extensions.openoffice.org/en/node/19481).

## In sardu

Ditzionàriu ortogràficu sardu pro Hunspell, in sa norma LSC (*Limba Sarda
Comuna*). Est su ditzionàriu de su **CROS 2.0 – Curretore Regionale Ortogràficu
Sardu** de sa Regione Autònoma de Sardigna, cun unas cantas curretziones
(versione 2.0.2).

- `sc_IT.dic`: 42.899 intradas, cun sas siglas de sas desinèntzias e sa
  categoria grammaticale.
- `sc_IT.aff`: 26 classes de afissos cun 1.060 règulas pro plurales, feminiles,
  diminutivos, coniugatziones e pronùmenes enclìticos.

Totu sos duos archìvios sunt in UTF-8. Sa divisione in sìllabas e sos sinònimos de
su CROS non sunt inoghe: in Ubuntu s'installant cun sos pachetes `hyphen-sc` e
`mythes-sc` de su PPA.

**Diferèntzias cun su CROS 2.0**

- `sc_IT.aff`: sas desinèntzias de sos verbos fiant marcadas comente sufissos
  de derivatzione (`ds:`) e non de flessione (`is:`), e su tempus e sa persone
  abarraiant in foras de su campu. Sa forma de base de sas paràulas cun cussas
  desinèntzias fiat isballiada (*faeddat* daiat *faeddaiant* imbetzes de
  *faeddare*), e duncas sos sinònimos de LibreOffice non funtzionaiant cun sos
  verbos coniugados. Su controllu ortogràficu e sos cussìgios non càmbiant.
- `sc_IT.dic`: annantas sas paràulas *illudriare* (cun *illùdrio*) e
  *illudriadu*, pro acontzare unu problema chi bi fiat ca una variante de sa paràula bi fiat in sos sinònimos ma mancaiat in su ditzionàriu.

**Impreu.** Cun Hunspell: `hunspell -d ./sc_IT testu.txt`. In Ubuntu, sos
pachetes de su PPA installant su ditzionàriu, sa partzidura in sìllabas e sos
sinònimos:

```sh
sudo add-apt-repository ppa:aplicatzionesinsardu/hunspell-sc
sudo apt install hunspell-sc hyphen-sc mythes-sc
```

**Annànghere o currègere paràulas.** Cada lìnia de `sc_IT.dic` cuntenet sa
paràula, a pustis de s'istanga sas siglas de sas desinèntzias, e in fines sa
categoria (`cantare/g po:verbu`). Su modu prus seguru pro isseberare sas siglas
est a las copiare dae una paràula chi si declinat o si coniugat in sa matessi
manera. Su cumandu `echo "cantare cantat cantende" | hunspell -d ./sc_IT -l`
ammustrat sas formas chi non reconnoschet: si no ammustrat nudda, sunt totus
curretas.

Si mancat una paràula o est isballiada, aberi una
[sinnalatzione](../../issues).

**Autores e litzèntzia.** Sos autores sunt sos chi sunt elencados in subra. Sa
litzèntzia est sa GNU Affero General Public License, versione 3 o imbeniente,
comente narant sas intestatziones de sos duos archìvios; su testu intreu est in
`LICENSE`. Sas intestatziones pedint fintzas de mantènnere sos nùmenes de sos
autores in cada versione modificada.
