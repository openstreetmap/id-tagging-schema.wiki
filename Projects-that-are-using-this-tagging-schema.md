A list of projects using the `id-tagging-schema`.

#### Contributing

You can add your project if it is not listed yet;<br/>
click 'Edit' button in top right and follow the existing format.<br/>
Projects are listed in mostly alphabetical order.

> [!TIP]
> Please add a Github User as Contact (`@example`) so we can ping those users for feedback or breaking changes.

| Repository (Link) | Use data | Data consumption process | Docs | Contact |
|---|---|---|---|---|
| [Cartes](https://codeberg.org/cartes/web) | Display labels | Using [this script](https://codeberg.org/cartes/web/src/branch/master/app/osmTagLabels.ts) | N/A | @laem | 
| [DinoData](https://github.com/simon04/dinodata) | Show POI information, edit basic POI data | N/A | [`🔗`](https://github.com/simon04/dinodata#openstreetmap-tag-editor) | [@simon04](https://github.com/simon04) | 
| [Every Door](https://github.com/Zverik/every_door) | Show, list, search, edit nodes and polygon tags, display labels<br/>Generate [custom presets](https://every-door.app/plugins/metadata/presets/#fields) (plugins) | Manual update with [this script](https://github.com/Zverik/every_door/blob/main/tools/json_to_sqlite.py) | [`🔗`](https://every-door.app/develop/presets/) | [@Zverik](https://github.com/Zverik) |
| [FairwayMapper](https://github.com/FairwayMapper/fairwaymapper) | Edit all data | N/A<br/><sub>not yet available</sub> | [`🔗`](https://community.openstreetmap.org/t/fairwaymapper-introducing-golfers-to-mapping/142814/51)<br/><sub>placeholder</sub> | [@colatricks](https://github.com/colatricks) |
| [GNOME Maps](https://gitlab.gnome.org/GNOME/gnome-maps) | Show POI information, edit basic POI data | Manual update before a release | [`🔗`](https://apps.gnome.org/Maps/) | [mlundblad](https://gitlab.gnome.org/mlundblad) at gitlab.gnome.org - or [create an issue](https://gitlab.gnome.org/GNOME/gnome-maps/-/work_items/1000#note_2867526) |
| [Go Map!!](https://github.com/bryceco/GoMap) | Show, list, search, edit all data | Manual update before a release | [`🔗`](https://github.com/bryceco/GoMap/blob/master/README.md#how-to-update-external-assets) | [@bryceco](https://github.com/bryceco) |
| [iD](https://github.com/openstreetmap/iD) | Show, list, search, edit all data | ... | [`🔗`](https://github.com/openstreetmap/iD/blob/develop/README.md#license) | |
| [Luftlinie](https://github.com/westnordost/Luftlinie) | Search | Updated as part of new release via [osmfeatures](https://github.com/westnordost/osmfeatures) | N/A | |
| [Map2Go](https://codeberg.org/2Go/Map2Go) | Show, list, search, edit all data | Manual update with [this script](https://codeberg.org/2Go/Map2Go/src/branch/main/Map2Go/Models/IDTaggingPresetCatalog.swift) | N/A | [@GA-Kevin-Codes](https://github.com/GA-Kevin-Codes)
| [Mapache](https://github.com/oxcar/mapache) | Edit | Using [this script](https://github.com/oxcar/mapache/blob/main/crates/presets/src/idschema.rs) | [`🔗`](https://github.com/oxcar/mapache/blob/main/docs/guide/presets-and-tags.md) | [@oxcar](https://github.com/oxcar) |
| [MapComplete](https://source.mapcomplete.org/MapComplete/MapComplete) | Shop icons | Using [this script](https://source.mapcomplete.org/MapComplete/MapComplete/src/branch/master/scripts/thieves/readIdPresets.ts) | N/A | @pietervdvn |
| [MapRoulette](https://github.com/maproulette/maproulette3) | Optional restriction of presets for iD and Rapid | Using [this script](https://github.com/maproulette/maproulette3/blob/develop/scripts/update_presets.js) | N/A | [@mvexel](https://github.com/mvexel) |
| [Name Suggestion Index](https://github.com/osmlab/name-suggestion-index) | Generate custom presets | Manual update with [this script](https://github.com/osmlab/name-suggestion-index/blob/main/scripts/dist_files.js) | N/A | [@bhousel](https://github.com/bhousel) |
| [OpenClimbing](https://github.com/jvaclavik/openclimbing) | Display fields on POIs, preset search, translations | ... | N/A | [@jvaclavik](https://github.com/jvaclavik) |
| [OpenPlaceFinder](https://github.com/mriekkinen/openplacefinder) | Search, display object type with icon in search results | Using [these scripts](https://github.com/mriekkinen/openplacefinder/tree/main/map-client/src/presets) | [`🔗`](https://github.com/mriekkinen/openplacefinder/blob/main/README.md#acknowledgements) | [last activity in 2022](https://github.com/mriekkinen/openplacefinder) |
| [OpenSeaMap-vector](https://github.com/k-yle/OpenSeaMap-vector) | Translations only (for seamark presets, and tag values) | [Pulled from npm](https://github.com/k-yle/OpenSeaMap-vector/blob/bbb13c67/packages/website/package.json#L29) at compile-time | [`🔗`](https://kyle.kiwi/OpenSeaMap-vector) | [@k-yle](https://github.com/k-yle) |
| [OsmAPP](https://github.com/zbycz/osmapp) | Display fields on POIs, preset search, translations | Fixed version in package.json + dynamic translations from CDN. Using [this script](https://github.com/zbycz/osmapp/blob/v1.9.0/src/services/tagging/idTaggingScheme.ts#L112). | N/A | [@zbycz](https://github.com/zbycz) |
| [OSM2Go](https://github.com/osm2go/osm2go) | Discardable tags | Using [this script](https://github.com/osm2go/osm2go/blob/master/data/discarded.py) | N/A | <br/>(note: last updated in 2024) |
| [Osm Go!](https://github.com/OsmTravel/OsmGo) | Show, list, search, edit POIs | ... | [`🔗`](https://github.com/OsmTravel/OsmGo/blob/master/CONTRIBUTING.md#id-presets) | <br/>(note: last updated in 2024) |
| [osm-gpui](https://github.com/iandees/osm-gpui) | Edit | Using [this script](https://github.com/iandees/osm-gpui/blob/main/src/presets.rs) | [`🔗`](https://github.com/iandees/osm-gpui#features) | [@iandees](https://github.com/iandees) |
| [Overpass Turbo](https://github.com/tyrasd/overpass-turbo) | Used in query wizard to resolve "free form" searches (e.g. "Hotel in Vienna") into OSM tags | Based on an ancient precursor of this tagging schema | N/A | |
| [OWL Map](https://github.com/EdwardBetts/owl-map/blob/main/matcher/api.py) | Display object type with documentation link in matcher results | Using [this script](https://github.com/EdwardBetts/owl-map/blob/main/matcher/api.py) | N/A | [?](https://github.com/EdwardBetts/owl-map/issues/17) |
| [Panoramax](https://gitlab.com/panoramax) | [Sequence descriptions, photos, annotations](https://docs.panoramax.fr/tags).<br/>Generate [custom presets](https://docs.panoramax.fr/tags/syntax/#panoramax). | Using [this script](https://gitlab.com/panoramax/server/tagging-presets/-/blob/main/id2pnx.js) | [`🔗`](https://gitlab.com/panoramax/server/tagging-presets/-/blob/main/README.md) | [@PanierAvide](https://github.com/PanierAvide) |
| [POISM](https://github.com/iandees/poism-py) | ... | Using [this script](https://github.com/iandees/poism-py/blob/master/osm_presets.py) | N/A | <br/>(note: last updated in 2024) |
| [QueerMap](https://github.com/qiekub/map) | Show, edit<br/>(similar to MapComplete) | ... | ... | <br/>(note: last updated in 2023)
| [Rapid](https://github.com/facebook/Rapid) | Show, list, search, edit all data | Fetch latest version from JSDelivr CDN | [`🔗`](https://github.com/facebook/Rapid/blob/main/API.md#presets) | @bhousel |
| [StreetComplete](https://github.com/streetcomplete/StreetComplete) | Display object type under quest question, shop overlay, objects overlay and some other minor functionality | Updated as part of new release via [osmfeatures](https://github.com/westnordost/osmfeatures) | [`🔗`](https://github.com/streetcomplete/StreetComplete/blob/master/CONTRIBUTING.md#id-presets) | [@westnordost](https://github.com/westnordost) |
| [taginfo](https://github.com/taginfo/taginfo) | Get discardable and deprecated tags | automatic [git clone of the main branch](https://github.com/taginfo/taginfo/blob/5f1d0e20/sources/sw/parse-id-tagging-schema.rb#L37-L41)| [`🔗`](https://taginfo.openstreetmap.org/reports/discardable_tags) | [@joto](https://github.com/joto)
| [Vespucci](https://github.com/MarcusWolschon/osmeditor4android) | For synonyms used for searching JOSM presets | ... | [`🔗`](https://github.com/MarcusWolschon/osmeditor4android/blob/master/README.md#related-projects) | [@simonpoole](https://github.com/simonpoole) |
| [XofY](https://watmildon.github.io/XofY) | Display tags on POIs, preset search | [fetched from npm via jsdelivr at build-time](https://github.com/watmildon/XofY/blob/229b1cadc41b1067e47825ff89f869263dbb6e12/scripts/build-presets.mjs#L38-L40) | [`🔗`](https://github.com/watmildon/XofY) | [@watmildon](https://github.com/watmildon) |
| [_Untitled_](https://github.com/Georift/poi-editor) by [georift](https://www.openstreetmap.org/user/georift) | ... | Using [this script](https://github.com/Georift/poi-editor/blob/main/src/App.tsx#L131) | N/A | <br/>(note: last updated in 2022) |
| [Open Glide](https://github.com/openglide) | ... | ... | [`🔗`](https://github.com/openglide/og-id-tagging-schema/tree/add-free-flight-presets) | |
| [gangerang/iD](https://github.com/gangerang/id-plus) | Fork of iD | Has new features and lots of specifics for New South Wales | N/A | [@gangerang](https://github.com/gangerang)<br/><sub>Alex Allchin<br/>([web](https://www.al3x.au/) / [osm](https://www.openstreetmap.org/user/AJ%20Allchin) / Discord: Gangerang)</sub> |
| [kaligrafy/iD](https://github.com/kaligrafy/iD) | Fork of iD (based on develop branch) | Has new features and lots of specifics for Quebec | N/A | [@kaligrafy](https://github.com/kaligrafy) | 
| [OpenHistoricalMap iD](https://github.com/OpenHistoricalMap/iD/) | Fork of iD | Same as iD, but with some overrides | N/A | [@1ec5](https://github.com/1ec5) |
| ... | ... | ... | ... | ... |