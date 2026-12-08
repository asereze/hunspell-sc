# hunspell-sc

Sardinian spelling dictionary for [Hunspell](https://hunspell.github.io),
in the LSC standard (*Limba Sarda Comuna*).

It is the dictionary of **CROS – Curretore Regionale Ortogràficu Sardu** 2.0,
the spell checker of the Autonomous Region of Sardinia, with corrections
(version 2.0.2).

*[In italiano più sotto.](#in-italiano)*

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
- `sc_IT.dic`: added *illudriare* (with *illùdrio*) and *illudriadu*.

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

## In italiano

Dizionario ortografico sardo per Hunspell, nella norma LSC (*Limba Sarda
Comuna*). È il dizionario del **CROS 2.0 – Curretore Regionale Ortogràficu
Sardu** della Regione Autònoma de Sardigna, con alcune correzioni (versione
2.0.2).

- `sc_IT.dic`: 42.899 voci, con le sigle delle desinenze e la categoria
  grammaticale.
- `sc_IT.aff`: 26 classi di affissi con 1.060 regole per plurali, femminili,
  diminutivi, coniugazioni e pronomi enclitici.

Entrambi i file sono in UTF-8. Sillabazione e sinonimi del CROS non sono qui:
su Ubuntu si installano con i pacchetti `hyphen-sc` e `mythes-sc` del PPA.

**Differenze dal CROS 2.0**

- `sc_IT.aff`: le desinenze dei verbi erano marcate come suffissi derivativi
  (`ds:`) invece che flessivi (`is:`), e tempo e persona restavano fuori dal
  campo. La forma base delle parole flesse era sbagliata (*faeddat* dava
  *faeddaiant* invece di *faeddare*), quindi i sinonimi di LibreOffice non
  funzionavano con i verbi coniugati. Il controllo ortografico e i
  suggerimenti non cambiano.
- `sc_IT.dic`: aggiunti *illudriare* (con *illùdrio*) e *illudriadu*.

**Uso.** Con Hunspell: `hunspell -d ./sc_IT testo.txt`. Su Ubuntu i pacchetti
del PPA installano dizionario, sillabazione e sinonimi:

```sh
sudo add-apt-repository ppa:aplicatzionesinsardu/hunspell-sc
sudo apt install hunspell-sc hyphen-sc mythes-sc
```

**Aggiungere o correggere parole.** Ogni riga di `sc_IT.dic` contiene la
parola, dopo la barra le sigle delle desinenze e poi la categoria
(`cantare/g po:verbu`). Il modo più sicuro per scegliere le sigle è copiarle
da una parola che si flette allo stesso modo. Il comando
`echo "cantare cantat cantende" | hunspell -d ./sc_IT -l` stampa le forme non
riconosciute: se non stampa nulla, sono tutte giuste.

Le parole mancanti o sbagliate si segnalano nelle [issue](../../issues).

**Autori e licenza.** Gli autori sono quelli elencati sopra. La licenza è la
GNU Affero General Public License, versione 3 o successiva, come dicono le
intestazioni dei due file; il testo completo è in `LICENSE`. Le intestazioni
chiedono anche di mantenere i nomi degli autori in ogni versione modificata.
