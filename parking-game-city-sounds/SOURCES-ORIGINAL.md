# Sound sources

`it-drivers.mp3` and `it-people.mp3` are short recordings of real people, one after the other. The `.json` beside each says where
every piece starts and when it is used. Three free collections:

- What is said with feeling (street talk, "Presto!"): [Emozionalmente](https://zenodo.org/records/12616095) by Fabio Catania,
  [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), volunteers acting short sentences.
- Words ("Attento!" from drivers, "Ciao"): [Multilingual Spoken Words Corpus](https://mlcommons.org/en/multilingual-spoken-words) by
  Mazumder et al., MLCommons (2021), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), from Mozilla Common Voice
  recordings by volunteers.
- Sounds without words (a gasp, an "oh", a grumble, a laugh): [EmoGator](https://github.com/fredbuhl/emogator) by Fred Buhl,
  [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) (the full text is also in `../lib/rapier-LICENSE.txt`).

Changes: cut to the phrase, word or sound, less bass, more edge, even loudness. The echo is added while you play. Built with `tools/voices.py`. The credits are on the start screen.
Do not try to find out who the speakers are. For another city, make files with its language and set `tongue` in `js/city.js`.

`cries.mp3` is what people on foot let out when the car frightens them, cut and made to sound some metres away by `tools/cries.py`.
From freesound.org:

- "Hey!": [man screaming HEY breaking voice](https://freesound.org/people/klankbeeld/sounds/368824/) by klankbeeld, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- a gasp: [Gasps](https://freesound.org/people/AderuMoro/sounds/213292/) by AderuMoro, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- a surprised cry and a frightened moan: [WOOH](https://freesound.org/people/Reitanna/sounds/242656/) and [scared uuuh](https://freesound.org/people/Reitanna/sounds/242662/)
  by Reitanna, public domain (CC0), no credit needed

`bumps.mp3` is a wheel dropping into a hole, mixed by `tools/bumps.py` from two free recordings, both public domain (CC0), no
credit needed: "impactSoft_heavy" from [Impact Sounds](https://kenney.nl/assets/impact-sounds) by Kenney, and "Big Thump" (saved as
`toolbox.wav`) from Toolbox Rummaging by [Ben Burnes](https://abstractionmusic.com).

`engine-twin.*` and `engine-four.*` are real cars at several engine speeds, pulling and coasting, cut into loops by `tools/engines.py`.
Both recordings are public domain (CC0), no credit needed: [a Fiat 500 of 1971 pulling away](https://freesound.org/people/martian/sounds/648365/)
by martian for the small car, and [a Peugeot 404 of 1964](https://freesound.org/people/Sadiquecat/sounds/647562/) by Sadiquecat for the saloon.
The railcar at the station is the Peugeot's engine at half speed, with rail joints made in code.

`horns.*` are real horns, cut by `tools/horns.py`, all public domain (CC0), no credit needed: the small car is [car horn](https://freesound.org/people/keweldog/sounds/182474/)
by keweldog; the saloon and other saloons are from [Old Car Horns](https://freesound.org/people/craigsmith/sounds/479995), the scooter from
[Car Horn Beeps](https://freesound.org/people/craigsmith/sounds/438616/), both by craigsmith from old film sound reels. The scooter's is a car's horn: no free recording of a scooter's was found.

Everything else is generated while you play, see `js/sound.js`.

`bells.mp3` is one stroke of [a church clock striking twelve](https://freesound.org/people/JarredGibb/sounds/219044/) by JarredGibb, a little lower, cut by
`tools/bells.py`. Public domain (CC0), no credit needed.

`street-*.mp3` is the background of the city, cut into endless loops by `tools/ambience.py`. All are field recordings from freesound.org,
all public domain (CC0), no credit needed:

- `hum`: [a distant highway](https://freesound.org/people/monotraum/sounds/208502/) by monotraum
- `rain`: [light rain in a city street](https://freesound.org/people/BonnyOrbit/sounds/380651/) by BonnyOrbit

These are switched off at the moment (`SWITCHED_ON` in `js/sound/ambience.js`):

- `swifts`: [a summer evening with swifts](https://freesound.org/people/Kinoton/sounds/611708/) by Kinoton
- `crickets`: [crickets at night](https://freesound.org/people/Defelozedd94/sounds/522298/) by Defelozedd94
- `dogs`: [dogs barking far away in a village at night](https://freesound.org/people/felix.blume/sounds/705299/) by felix.blume
- `market`: [the market on Campo de' Fiori in Rome, 1999](https://freesound.org/people/lollosound/sounds/159614/) by lollosound
- `tavern`: [an old restaurant in Naples](https://freesound.org/people/extrafonia/sounds/321626/) by extrafonia
- `workshop`: [a blacksmith](https://freesound.org/people/Emmaproductions/sounds/254371/) by Emmaproductions
- `fountain`: [a small fountain](https://freesound.org/people/martats/sounds/156969/) by martats
