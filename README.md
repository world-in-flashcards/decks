# World in Flashcards: prebuilt decks

Anki decks of the world's countries, territories and their first-level subdivisions, and the second-level
subdivisions of 17 countries: where each one is, its flags and emblems, its capital, its internet domain,
currency and calling code, and its name in English and in its own language, with pronunciations. They also hold the
world's currencies, and its oceans, seas, straits and largest lakes.

Each version is a [GitHub Release](https://github.com/world-in-flashcards/decks/releases) with these files
attached:

- `World_in_Flashcards.apkg` - the full deck, to import into Anki;
- `World_in_Flashcards_Europe.apkg`, `World_in_Flashcards_Asia_and_Oceania.apkg` and
  `World_in_Flashcards_Africa_and_the_Americas.apkg` - the places of one part of the world each;
- `World_in_Flashcards_More_Second_Level_Subdivisions.apkg` - the second-level subdivisions of six countries that the
  three decks above do not hold;
- `World_in_Flashcards_Currencies.apkg` - the currencies alone;
- `World_in_Flashcards_Physical_Geography.apkg` - the oceans, seas, straits and lakes alone;
- `manifest.json` - every note's code, fields and media files, so the deck can be checked without opening Anki;
- `capital_points.tsv` and `capital_points.README.txt` - the capital points the cards show, and their licence
  note (see [Licence](#licence)).

## What the cards look like

Five cards from the world deck, the question on the left and the answer on the right, rendered from the deck's
card templates at phone width, without Anki's window around them.

<table>
<tr><th>Question</th><th>Answer</th></tr>
<tr><td colspan="2"><b>Map -> place.</b> The place highlighted on its country's map, with a closer view and its
place on the globe. The answer gives the English and native names, the IPA and recordings.</td></tr>
<tr><td valign="top"><img src="images/map-front.png" width="360" alt="Map card question: Kerala highlighted on a map of India"></td>
<td valign="top"><img src="images/map-back.png" width="360" alt="Map card answer: Kerala, its name in Malayalam and its IPA"></td></tr>
<tr><td colspan="2"><b>Flag -> place.</b> Lettering that names the place is painted out of the question's
picture; the answer shows the flag as published, with the place's map.</td></tr>
<tr><td valign="top"><img src="images/flag-front.png" width="360" alt="Flag card question: the flag of Kansas with its name painted out"></td>
<td valign="top"><img src="images/flag-back.png" width="360" alt="Flag card answer: the flag of Kansas as published, and its map"></td></tr>
<tr><td colspan="2"><b>Place -> map.</b> Tap the place on its country's map; the answer judges the tap and
shows where the place is.</td></tr>
<tr><td valign="top"><img src="images/tap-front.png" width="360" alt="Tap card question: Bavaria, and a blank map of Germany's states"></td>
<td valign="top"><img src="images/tap-back.png" width="360" alt="Tap card answer: the tap on Bavaria judged a hit"></td></tr>
<tr><td colspan="2">A miss on the same kind of card: the answer marks the tap, names the place tapped and shows
the one asked.</td></tr>
<tr><td valign="top"><img src="images/miss-front.png" width="360" alt="Tap card question: Chiang Mai Province, and a blank map of Thailand's provinces"></td>
<td valign="top"><img src="images/miss-back.png" width="360" alt="Tap card answer: a tap on Chiang Rai Province judged a miss, Chiang Mai Province shown"></td></tr>
<tr><td colspan="2"><b>Capital -> place.</b> The capital in English and in its own languages; the answer marks
it on the place's map.</td></tr>
<tr><td valign="top"><img src="images/capital-front.png" width="360" alt="Capital card question: Chur, in German and Romansh"></td>
<td valign="top"><img src="images/capital-back.png" width="360" alt="Capital card answer: Grisons, with Chur marked on its map"></td></tr>
</table>

## What is in it

Three kinds of note: a place, a currency and a body of water. A note makes only the cards its fields can fill.

**Places.** One note per country, territory, subdivision or other area, keyed on its ISO 3166 code; where ISO has none,
on a GADM code or a code of the project's own (Kosovo's `KOS`):

| card | asks |
|---|---|
| Flag -> place (up to five) | which place flies this flag? |
| Emblem -> place (up to two) | whose coat of arms, seal or logo is this? |
| Map -> place | which place is highlighted? |
| Capital -> place | which place has this capital? |
| Place -> capital | what is this place's capital? |
| Place -> flag | what does this place's flag look like? |
| Place -> map | tap the place on the map |
| Domain -> place | whose internet domain is this? |
| Place -> domain | what is this place's internet domain? |
| Place -> currency | what is this place's currency? |
| Calling code -> place | whose calling code is this? |
| Place -> calling code | what is this place's calling code? |

Every back shows a "More about ..." fold (languages, status, every flag and emblem, ISO codes, currency, calling
code, internet domain) and the sources the card's content came from. A back that answers with a place also shows its
native name and IPA, and a flag's or emblem's own card says why the picture looks as it does. The currency card's
answer and the fold say what the currency is named after, where its article says. On the question side, a flag's or
emblem's lettering that would give the answer away is painted out; the back shows the picture as published.

**Currencies.** One note per currency, 157 in all:

| card | asks |
|---|---|
| Code -> currency | which currency has this ISO 4217 code? |
| Currency -> code | what is this currency's code? |
| Sign -> currency | whose sign is this? Only where no other currency shares the sign |
| Fraction -> subunit (up to three) | what is 1/100, or another fraction, of this currency called? |
| Subunit -> currency (up to three) | which currency is divided into this? Only where no other currency's subunit has the name |

The backs show the native names, the places that use the currency, its issuer, the date it was adopted and, where its
article says, what it is named after.

**Oceans, seas, straits and lakes.** One note per body of water, 460 in all: the oceans, the seas, gulfs, bays
and well-known straits, every lake, lagoon and reservoir of at least 1,000 km², and well-known smaller ones:

| card | asks |
|---|---|
| Map -> water | which ocean, body of water or lake is highlighted? |
| Water -> map | tap it on the map |

The backs show the countries on its shore, the larger water it is part of or flows into, and its area, depth, length or
surface height where a source gives them. A tap in a smaller sea that lies inside the one asked counts as right.

In the full deck, the places are in `World in Flashcards::Regions`, the currencies in `World in Flashcards::Currencies`
and the waters in `World in Flashcards::Physical`, under a top-level `World in Flashcards` whose description lists the
data sources. Each of the other six files is a single deck (see [The full deck or a part](#the-full-deck-or-a-part)).

Tags, all under `WiF::`, let you study a part of the world:

- `WiF::continent::africa::western-africa` - UN M49 regions;
- `WiF::country::France` - a country with its subdivisions, its dependencies and the waters on its shore. Where a country
  has second-level cards, `WiF::country::Belgium::Flemish_Region` is a first-level subdivision with those in it. A lake also
  has the tags of the subdivisions on its shore;
- `WiF::level::country-or-territory`, `WiF::level::subdivision`, `WiF::level::second-level-subdivision`,
  `WiF::level::other-area` (areas that are neither, such as Zanzibar, England's ceremonial counties and Tenerife);
- `WiF::region-type::sovereign-state` and the other types;
- `WiF::feature::landlocked`, `WiF::feature::eponymous` (the capital is named like the place) and others;
- `WiF::currency-type::national`, `WiF::currency-type::union` (a currency several countries share, such as the euro) and
  two more, on the currencies;
- `WiF::physical-type::water::lake`, `WiF::physical-type::water::sea` and the other types, and `WiF::ocean::pacific` and
  the other oceans, on the waters.

In the browser, search for example `tag:WiF::continent::europe tag:WiF::level::country-or-territory`, then use
it as a filtered deck.

## Importing

1. Install Anki on a computer (https://apps.ankiweb.net/).
2. Download `World_in_Flashcards.apkg`, or one or more of the six smaller decks, from the latest release's page, under
   **Assets**.
3. In Anki: **File > Import**, choose the file, and import with the default options.
4. Sync, if you study on a phone or on AnkiWeb.

The decks are large (the world deck is about 580 MB, each of the three parts of the world
147 to 169 MB, mostly maps and flags), so the first sync takes a while.

Pronunciations play automatically on the cards that have them. To stop that, tick **Don't play audio
automatically** in the deck's options (the Audio section).

The tap-the-place cards were tested on Anki for desktop, AnkiDroid and AnkiWeb. Night mode is supported.

## The full deck or a part

If you want the whole world, take the full deck: it holds everything the six smaller decks do. Each of those is a deck of
its own, and no card is in two of them. The places of each part of the world:

| deck | countries and territories | first-level subdivisions | second-level subdivisions | other areas | notes | cards | size |
|---|---|---|---|---|---|---|---|
| World in Flashcards: Europe | 54 | 926 | 266: Belgium, Bosnia and Herzegovina, France, Italy, Spain | 65 | 1,311 | 8,445 | 169 MB |
| World in Flashcards: Asia and Oceania | 90 | 1,254 | 185: Bangladesh, Fiji, the Philippines, Sri Lanka | 4 | 1,533 | 8,601 | 147 MB |
| World in Flashcards: Africa and the Americas | 136 | 1,668 | 108: Côte d'Ivoire, Morocco, Spain's Canary Islands | 10 | 1,922 | 10,832 | 169 MB |

And the rest:

| deck | holds | notes | cards | size |
|---|---|---|---|---|
| World in Flashcards: More Second-Level Subdivisions | China's 332 prefecture-level divisions, 194 provinces of Peru, Nepal's 77 districts, the 65 council areas, counties and districts of Scotland, Wales and Northern Ireland, South Africa's 52 district and metropolitan municipalities, Rwanda's 30 districts | 750 | 3,561 | 68 MB |
| World in Flashcards: Currencies | the currencies | 157 | 575 | 3 MB |
| World in Flashcards: Physical Geography | the oceans, seas, straits and lakes | 460 | 920 | 26 MB |

The other areas are:

- in Europe, England's 48 ceremonial counties, Germany's ten regional bodies above the district (Bavaria's seven
  districts, the Palatinate, the Rhineland and Westphalia-Lippe), four of the Balearic Islands, the Val d'Aran, Alsace and
  Vojvodina;
- in Asia and Oceania, the West Bank, the Gaza Strip, the Kurdistan Region and Easter Island;
- in Africa and the Americas, seven of the Canary Islands, Zanzibar, Nevis and Abyei. (Antarctica is in this deck too.)

Places are sorted by the UN's regions, each place by where it lies. Three countries on two continents are divided:

- Russia and 62 of its subdivisions are in Europe, the other 27 in Asia and Oceania;
- Turkey and 77 of its provinces are in Asia and Oceania, the other 4, Istanbul among them, in Europe;
- Egypt and 25 of its governorates are in Africa and the Americas, the two of Sinai in Asia and Oceania.

Regions and territories overseas are likewise where they lie: Hawaii and Easter Island are in Asia and Oceania, and the
Canary Islands and Greenland are in Africa and the Americas.

If you start with a smaller deck and import the full deck later, nothing is duplicated and your reviews are kept, but the
smaller deck's cards stay in it. To join them, select them in Anki's browser and choose **Change Deck** to
`World in Flashcards::Regions` (`::Currencies` for the currencies, `::Physical` for the waters); later updates leave them
there. Update with the same files you started with, or with the full deck once you have joined them.

## Updating to a new version

Import the new version of the file you have, with the default options:

- **the full deck**: the new full deck. New places arrive in `World in Flashcards::Regions`, the currencies and the waters
  in `::Currencies` and `::Physical` beside it;
- **one or more of the three parts of the world**: the new file of each. They keep the second-level subdivisions they had.
  Those of China, Nepal, Peru, Rwanda, South Africa and the United Kingdom, the currencies and the waters are not in them:
  import the other three files too if you want them;
- if you have the full deck, do not import a smaller file for what is new: its new cards would arrive in the smaller deck.

Every note keeps the same identity from version to version, so the import **updates** your notes in place: your review
history and scheduling are kept, and no duplicates appear.

**From 2026-12-06 or earlier, this once:** the 2026-12-17 version added a field to the note type for places, so import
with **Merge note types** ticked and **Update notes** set to **Always**. Your review history and
scheduling are kept, and the next sync is a one-way full sync from this computer: sync your other devices before the
import, and choose **Upload to AnkiWeb** when Anki asks. With the default options none of your
notes is updated, and the new ones arrive under a second note type. The 2026-12-31 version adds two
note types, for the currencies and the waters, and changes no field of the old one, so from 2026-12-17 or later the
default options are right. A later version that changes a note type's fields says so in its release notes.

Anki remembers the options of your last import. If you used the two above, untick **Merge note types** and set
**Update notes** back to **If newer** at the next import: those are the default options.

- Anki's default is to update a note only from a newer file, and every release is newer than the last. A note you changed
  after a release was made keeps your change, and that release does not update it.
- Any other note is replaced whole: an edit you made to one of its fields is lost, and so is a tag you added to it. Keep
  what you write yourself in notes of your own, not in the deck's.
- A card new in the release arrives in the deck its file names, even if you moved the old ones
  elsewhere; cards you moved stay where you put them.
- A card whose picture was dropped, because it was not the place's own, is left empty: **Tools > Empty Cards** removes it.
- A region removed from a release (a unit that was abolished, say) is not deleted from your collection: the
  changelog lists it, and you can delete it yourself.

What changed in each version is in [CHANGELOG.md](CHANGELOG.md).

## Reporting an error

Open an [issue](https://github.com/world-in-flashcards/decks/issues): name the card (its English name, or the
code from the manifest), what it says, what it should say, and a source if you have one.

## Licence

This project's own work - the card text, the maps and the deck as a compilation - is under the
[MIT License](LICENSE), Copyright (c) 2026 Jens Nordmark; the pictures it redraws are CC0.

Every map, picture and recording **also keeps its source's own terms**, named under "Sources" on the back of
its card. In particular:

- **Non-commercial only.** Some sources allow only non-commercial use: GADM's boundary data (from which many
  subdivision maps are drawn), Marine Regions' IHO Sea Areas (CC BY-NC-SA, from which many
  seas are drawn) and the drawings from FOTW Flags Of The World. Do not sell the deck or use it commercially.
- **Share-alike.** The maps of Austria's and Greenland's subdivisions are CC BY-SA (from the Government of
  Austria's data via GADM, and from geoBoundaries' Wikipedia-derived file for Greenland), as are the flags and
  emblems whose own licence is CC BY-SA.
- **OpenStreetMap.** Maps drawn with OpenStreetMap data say so under the map. The capital points the cards
  show are released beside each deck as `capital_points.tsv`, under the Open Database License (ODbL) 1.0, as
  its licence note explains.
- **FOTW Flags Of The World.** Flags and emblems drawn by FOTW's contributors are used under the site's terms,
  https://www.crwflags.com/fotw/flags/disclaim.html: at most 5% of its images, the author and the site
  quoted, non-commercial and non-political use only. Each such picture's card names its author and the site;
  the terms' full text is in the deck description and in `manifest.json`.

## Data sources

**Maps**
- Natural Earth - public domain - https://www.naturalearthdata.com/
- GADM 4.1 - https://gadm.org/; Austria's data the Government of Austria's, CC BY-SA 2.0
- geoBoundaries (gbOpen) - each country's file under its own licence (CC BY, CC BY-SA, ODbL, the Open Government
  Licence or public domain), named on its cards - https://www.geoboundaries.org/
- Overture Maps Foundation, divisions and base (OpenStreetMap contributors, ODbL 1.0; Esri Community Maps,
  CC0) - https://overturemaps.org/
- OCHA Common Operational Datasets, administrative boundaries (COD-AB), via HDX - CC BY-IGO -
  https://data.humdata.org/
- World Bank Official Boundaries - CC BY 4.0 - https://datacatalog.worldbank.org/
- Marine Regions: Maritime Boundaries (EEZ) v12, Global Oceans and Seas v1 and the gazetteer - CC BY 4.0; IHO
  Sea Areas v3 - CC BY-NC-SA 4.0 - https://www.marineregions.org/
- SeaVoX Salt and Fresh Water Body Gazetteer v19, British Oceanographic Data Centre, through Marine Regions -
  CC BY 4.0
- HydroLAKES 1.0, Messager et al. (2016) - CC BY 4.0 - https://www.hydrosheds.org/products/hydrolakes

**Flags and emblems**
- Wikimedia Commons and Wikipedia, government websites, and FOTW Flags Of The World - each picture's file,
  author and licence on its card.
- Redrawn pictures: drawn by World in Flashcards Map Renderer, CC0.

**Names, facts and codes**
- Wikipedia and Wiktionary - CC BY-SA 4.0; Wikidata - CC0
- GeoNames - CC BY 4.0 - https://www.geonames.org/
- PCGN Toponymic Factfiles - Open Government Licence v3.0
- UN M49 standard regions - UN Statistics Division
- ISO 3166, ISO 4217 (List One), the ITU's country codes and IANA's root zone, for the codes

**Pronunciations**
- Wikimedia Commons and Lingua Libre - each recording's file, author and licence on its card.
- Voice of America Pronunciation Guide - public domain.
