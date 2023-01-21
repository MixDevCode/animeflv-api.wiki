# getOnAir()

La función `getOnAir` busca en el sitio web y devuelve un arreglo con los animes que actualmente están siendo transmitidos. Cada objeto en el arreglo contiene información como el título, el tipo, el id, y la url del anime. Estos objetos están ordenados de acuerdo a su fecha de transmisión, los animes más recientes estarán en la parte inferior del arreglo.

## Ejemplos de Uso

### TypeScript
```ts
import { getOnAir } from 'animeflv-api-ts';

getOnAir().then((result) => {
    console.log(result);
});
```
### JavaScript
```js
const { getOnAir } = require('animeflv-api-ts');

getOnAir().then((result) => {
    console.log(result);
});
```

## Respuesta
Devuelve un JSON de tipo [AnimeOnAirData](Datatypes#animeonairdata).

> **Note** En caso de error, devuelve `null`.

```js
[
  {
    title: 'One Piece Anime',
    type: 'Anime',
    id: 'one-piece-tv',
    url: 'https://www3.animeflv.net/anime/one-piece-tv'
  },
  {
    title: 'Detective Conan Anime',
    type: 'Anime',
    id: 'detective-conan',
    url: 'https://www3.animeflv.net/anime/detective-conan'
  },
  {
    title: 'Boruto: Naruto Next Generations Anime',
    type: 'Anime',
    id: 'boruto-naruto-next-generations-tv',
    url: 'https://www3.animeflv.net/anime/boruto-naruto-next-generations-tv'
  },
  {
    title: 'IDOLiSH7: Third Beat! Anime',
    type: 'Anime',
    id: 'idolish7-third-beat',
    url: 'https://www3.animeflv.net/anime/idolish7-third-beat'
  },
  {
    title: 'Digimon Ghost Game Anime',
    type: 'Anime',
    id: 'digimon-ghost-game',
    url: 'https://www3.animeflv.net/anime/digimon-ghost-game'
  },
  {
    title: 'Shadowverse Flame Anime',
    type: 'Anime',
    id: 'shadowverse-flame',
    url: 'https://www3.animeflv.net/anime/shadowverse-flame'
  },
  {
    title: 'Isekai Ojisan Anime',
    type: 'Anime',
    id: 'isekai-ojisan',
    url: 'https://www3.animeflv.net/anime/isekai-ojisan'
  },
  {
    title: 'Dungeon ni Deai wo Motomeru no wa Machigatteiru Darou ka IV Anime',
    type: 'Anime',
    id: 'dungeon-ni-deai-wo-motomeru-no-wa-machigatteiru-darou-ka-iv-shin-shou-meikyuuhen',
    url: 'https://www3.animeflv.net/anime/dungeon-ni-deai-wo-motomeru-no-wa-machigatteiru-darou-ka-iv-shin-shou-meikyuuhen'
  },
  {
    title: 'Boku no Hero Academia 6th Season Anime',
    type: 'Anime',
    id: 'boku-no-hero-academia-6th-season',
    url: 'https://www3.animeflv.net/anime/boku-no-hero-academia-6th-season'
  },
  {
    title: 'Kage no Jitsuryokusha ni Naritakute! Anime',
    type: 'Anime',
    id: 'kage-no-jitsuryokusha-ni-naritakute',
    url: 'https://www3.animeflv.net/anime/kage-no-jitsuryokusha-ni-naritakute'
  },
  {
    title: 'Mairimashita! Iruma-kun 3rd Season Anime',
    type: 'Anime',
    id: 'mairimashita-irumakun-3rd-season',
    url: 'https://www3.animeflv.net/anime/mairimashita-irumakun-3rd-season'
  },
  {
    title: 'Blue Lock Anime',
    type: 'Anime',
    id: 'blue-lock',
    url: 'https://www3.animeflv.net/anime/blue-lock'
  },
  {
    title: 'Yowamushi Pedal: Limit Break Anime',
    type: 'Anime',
    id: 'yowamushi-pedal-limit-break',
    url: 'https://www3.animeflv.net/anime/yowamushi-pedal-limit-break'
  },
  {
    title: 'Urusei Yatsura (2022) Anime',
    type: 'Anime',
    id: 'urusei-yatsura-2022',
    url: 'https://www3.animeflv.net/anime/urusei-yatsura-2022'
  },
  {
    title: 'Fumetsu no Anata e 2nd Season Anime',
    type: 'Anime',
    id: 'fumetsu-no-anata-e-2nd-season',
    url: 'https://www3.animeflv.net/anime/fumetsu-no-anata-e-2nd-season'
  },
  {
    title: 'KanColle: Itsuka Ano Umi de Anime',
    type: 'Anime',
    id: 'kancolle-itsuka-ano-umi-de',
    url: 'https://www3.animeflv.net/anime/kancolle-itsuka-ano-umi-de'
  },
  {
    title: 'Ningen Fushin no Boukensha-tachi ga Sekai wo Sukuu you desu Anime',
    type: 'Anime',
    id: 'ningen-fushin-no-boukenshatachi-ga-sekai-wo-sukuu-you-desu',
    url: 'https://www3.animeflv.net/anime/ningen-fushin-no-boukenshatachi-ga-sekai-wo-sukuu-you-desu'
  },
  {
    title: 'Tensei Oujo to Tensai Reijou no Mahou Kakumei Anime',
    type: 'Anime',
    id: 'tensei-oujo-to-tensai-reijou-no-mahou-kakumei',
    url: 'https://www3.animeflv.net/anime/tensei-oujo-to-tensai-reijou-no-mahou-kakumei'
  },
  {
    title: 'Bungou Stray Dogs 4th Season Anime',
    type: 'Anime',
    id: 'bungou-stray-dogs-4th-season',
    url: 'https://www3.animeflv.net/anime/bungou-stray-dogs-4th-season'
  },
  {
    title: 'Koori Zokusei Danshi to Cool na Douryou Joshi Anime',
    type: 'Anime',
    id: 'koori-zokusei-danshi-to-cool-na-douryou-joshi',
    url: 'https://www3.animeflv.net/anime/koori-zokusei-danshi-to-cool-na-douryou-joshi'
  },
  {
    title: 'Technoroid: Overmind Anime',
    type: 'Anime',
    id: 'technoroid-overmind',
    url: 'https://www3.animeflv.net/anime/technoroid-overmind'
  },
  {
    title: 'Tomo-chan wa Onnanoko! Anime',
    type: 'Anime',
    id: 'tomochan-wa-onnanoko',
    url: 'https://www3.animeflv.net/anime/tomochan-wa-onnanoko'
  },
  {
    title: 'Tsurune: Tsunagari no Issha Anime',
    type: 'Anime',
    id: 'tsurune-tsunagari-no-issha',
    url: 'https://www3.animeflv.net/anime/tsurune-tsunagari-no-issha'
  },
  {
    title: 'Inu ni Nattara Suki na Hito ni Hirowareta. Anime',
    type: 'Anime',
    id: 'inu-ni-nattara-suki-na-hito-ni-hirowareta',
    url: 'https://www3.animeflv.net/anime/inu-ni-nattara-suki-na-hito-ni-hirowareta'
  },
  {
    title: 'Revenger Anime',
    type: 'Anime',
    id: 'revenger',
    url: 'https://www3.animeflv.net/anime/revenger'
  },
  {
    title: 'Oniichan wa Oshimai! Anime',
    type: 'Anime',
    id: 'oniichan-wa-oshimai',
    url: 'https://www3.animeflv.net/anime/oniichan-wa-oshimai'
  },
  {
    title: 'Spy Kyoushitsu Anime',
    type: 'Anime',
    id: 'spy-kyoushitsu',
    url: 'https://www3.animeflv.net/anime/spy-kyoushitsu'
  },
  {
    title: 'Hyouken no Majutsushi ga Sekai wo Suberu Anime',
    type: 'Anime',
    id: 'hyouken-no-majutsushi-ga-sekai-wo-suberu',
    url: 'https://www3.animeflv.net/anime/hyouken-no-majutsushi-ga-sekai-wo-suberu'
  },
  {
    title: 'Sugar Apple Fairy Tale Anime',
    type: 'Anime',
    id: 'sugar-apple-fairy-tale',
    url: 'https://www3.animeflv.net/anime/sugar-apple-fairy-tale'
  },
  {
    title: 'The Legend of Heroes: Sen no Kiseki - Northern War Anime',
    type: 'Anime',
    id: 'the-legend-of-heroes-sen-no-kiseki-northern-war',
    url: 'https://www3.animeflv.net/anime/the-legend-of-heroes-sen-no-kiseki-northern-war'
  },
  {
    title: 'Nijiyon Animation Anime',
    type: 'Anime',
    id: 'nijiyon-animation',
    url: 'https://www3.animeflv.net/anime/nijiyon-animation'
  },
  {
    title: 'Isekai Nonbiri Nouka Anime',
    type: 'Anime',
    id: 'isekai-nonbiri-nouka',
    url: 'https://www3.animeflv.net/anime/isekai-nonbiri-nouka'
  },
  {
    title: 'Buddy Daddies Anime',
    type: 'Anime',
    id: 'buddy-daddies',
    url: 'https://www3.animeflv.net/anime/buddy-daddies'
  },
  {
    title: 'Ars no Kyojuu Anime',
    type: 'Anime',
    id: 'ars-no-kyojuu',
    url: 'https://www3.animeflv.net/anime/ars-no-kyojuu'
  },
  {
    title: 'Tsundere Akuyaku Reijou Liselotte to Jikkyou no Endou-kun to Kaisetsu no Kobayashi-san Anime',
    type: 'Anime',
    id: 'tsundere-akuyaku-reijou-liselotte-to-jikkyou-no-endoukun-to-kaisetsu-no-kobayashisan',
    url: 'https://www3.animeflv.net/anime/tsundere-akuyaku-reijou-liselotte-to-jikkyou-no-endoukun-to-kaisetsu-no-kobayashisan'
  },
  {
    title: 'Otonari no Tenshi-sama ni Itsunomanika Dame Ningen ni Sareteita Ken Anime',
    type: 'Anime',
    id: 'otonari-no-tenshisama-ni-itsunomanika-dame-ningen-ni-sareteita-ken',
    url: 'https://www3.animeflv.net/anime/otonari-no-tenshisama-ni-itsunomanika-dame-ningen-ni-sareteita-ken'
  },
  {
    title: 'Trigun Stampede Anime',
    type: 'Anime',
    id: 'trigun-stampede',
    url: 'https://www3.animeflv.net/anime/trigun-stampede'
  },
  {
    title: 'UniteUp! Anime',
    type: 'Anime',
    id: 'uniteup',
    url: 'https://www3.animeflv.net/anime/uniteup'
  },
  {
    title: 'NieR:Automata Ver1.1a Anime',
    type: 'Anime',
    id: 'nierautomata-ver11a',
    url: 'https://www3.animeflv.net/anime/nierautomata-ver11a'
  },
  {
    title: 'Maou Gakuin no Futekigousha II Anime',
    type: 'Anime',
    id: 'maou-gakuin-no-futekigousha-ii',
    url: 'https://www3.animeflv.net/anime/maou-gakuin-no-futekigousha-ii'
  },
  {
    title: 'Tokyo Revengers: Seiya Kessen-hen Anime',
    type: 'Anime',
    id: 'tokyo-revengers-seiya-kessenhen',
    url: 'https://www3.animeflv.net/anime/tokyo-revengers-seiya-kessenhen'
  },
  {
    title: 'Saikyou Onmyouji no Isekai Tenseiki Anime',
    type: 'Anime',
    id: 'saikyou-onmyouji-no-isekai-tenseiki',
    url: 'https://www3.animeflv.net/anime/saikyou-onmyouji-no-isekai-tenseiki'
  },
  {
    title: 'Ijiranaide, Nagatoro-san 2nd Attack Anime',
    type: 'Anime',
    id: 'ijiranaide-nagatorosan-2nd-attack',
    url: 'https://www3.animeflv.net/anime/ijiranaide-nagatorosan-2nd-attack'
  },
  {
    title: 'Kaiko sareta Ankoku Heishi (30-dai) no Slow na Second Life Anime',
    type: 'Anime',
    id: 'kaiko-sareta-ankoku-heishi-30dai-no-slow-na-second-life',
    url: 'https://www3.animeflv.net/anime/kaiko-sareta-ankoku-heishi-30dai-no-slow-na-second-life'
  },
  {
    title: 'Rougo ni Sonaete Isekai de 8-manmai no Kinka wo Tamemasu Anime',
    type: 'Anime',
    id: 'rougo-ni-sonaete-isekai-de-8manmai-no-kinka-wo-tamemasu',
    url: 'https://www3.animeflv.net/anime/rougo-ni-sonaete-isekai-de-8manmai-no-kinka-wo-tamemasu'
  },
  {
    title: 'Nokemono-tachi no Yoru Anime',
    type: 'Anime',
    id: 'nokemonotachi-no-yoru',
    url: 'https://www3.animeflv.net/anime/nokemonotachi-no-yoru'
  },
  {
    title: 'Kami-tachi ni Hirowareta Otoko 2nd Season Anime',
    type: 'Anime',
    id: 'kamitachi-ni-hirowareta-otoko-2nd-season',
    url: 'https://www3.animeflv.net/anime/kamitachi-ni-hirowareta-otoko-2nd-season'
  },
  {
    title: 'Benriya Saitou-san, Isekai ni Iku Anime',
    type: 'Anime',
    id: 'benriya-saitousan-isekai-ni-iku',
    url: 'https://www3.animeflv.net/anime/benriya-saitousan-isekai-ni-iku'
  },
  {
    title: 'Kyokou Suiri Season 2 Anime',
    type: 'Anime',
    id: 'kyokou-suiri-season-2',
    url: 'https://www3.animeflv.net/anime/kyokou-suiri-season-2'
  },
  {
    title: 'D4DJ All Mix Anime',
    type: 'Anime',
    id: 'd4dj-all-mix',
    url: 'https://www3.animeflv.net/anime/d4dj-all-mix'
  },
  {
    title: 'Mou Ippon! Anime',
    type: 'Anime',
    id: 'mou-ippon',
    url: 'https://www3.animeflv.net/anime/mou-ippon'
  },
  {
    title: 'High Card Anime',
    type: 'Anime',
    id: 'high-card',
    url: 'https://www3.animeflv.net/anime/high-card'
  },
  {
    title: 'Kyuuketsuki Sugu Shinu 2 Anime',
    type: 'Anime',
    id: 'kyuuketsuki-sugu-shinu-2',
    url: 'https://www3.animeflv.net/anime/kyuuketsuki-sugu-shinu-2'
  },
  {
    title: 'Vinland Saga Season 2 Anime',
    type: 'Anime',
    id: 'vinland-saga-season-2',
    url: 'https://www3.animeflv.net/anime/vinland-saga-season-2'
  },
  {
    title: 'Mononogatari Anime',
    type: 'Anime',
    id: 'mononogatari',
    url: 'https://www3.animeflv.net/anime/mononogatari'
  },
  {
    title: 'Ayakashi Triangle Anime',
    type: 'Anime',
    id: 'ayakashi-triangle',
    url: 'https://www3.animeflv.net/anime/ayakashi-triangle'
  },
  {
    title: 'Eiyuuou, Bu wo Kiwameru Tame Tenseisu: Soshite, Sekai Saikyou no Minarai Kishi♀ Anime',
    type: 'Anime',
    id: 'eiyuuou-bu-wo-kiwameru-tame-tenseisu-soshite-sekai-saikyou-no-minarai-kishi',
    url: 'https://www3.animeflv.net/anime/eiyuuou-bu-wo-kiwameru-tame-tenseisu-soshite-sekai-saikyou-no-minarai-kishi'
  },
  {
    title: 'Tondemo Skill de Isekai Hourou Meshi Anime',
    type: 'Anime',
    id: 'tondemo-skill-de-isekai-hourou-meshi',
    url: 'https://www3.animeflv.net/anime/tondemo-skill-de-isekai-hourou-meshi'
  },
  {
    title: 'Kubo-san wa Mob wo Yurusanai Anime',
    type: 'Anime',
    id: 'kubosan-wa-mob-wo-yurusanai',
    url: 'https://www3.animeflv.net/anime/kubosan-wa-mob-wo-yurusanai'
  },
  {
    title: 'Itai no wa Iya nano de Bougyoryoku ni Kyokufuri Shitai to Omoimasu. 2 Anime',
    type: 'Anime',
    id: 'itai-no-wa-iya-nano-de-bougyoryoku-ni-kyokufuri-shitai-to-omoimasu-2',
    url: 'https://www3.animeflv.net/anime/itai-no-wa-iya-nano-de-bougyoryoku-ni-kyokufuri-shitai-to-omoimasu-2'
  },
  {
    title: 'Ooyukiumi no Kaina Anime',
    type: 'Anime',
    id: 'ooyukiumi-no-kaina',
    url: 'https://www3.animeflv.net/anime/ooyukiumi-no-kaina'
  },
  {
    title: 'Shin Shinka no Mi: Shiranai Uchi ni Kachigumi Jinsei Anime',
    type: 'Anime',
    id: 'shin-shinka-no-mi-shiranai-uchi-ni-kachigumi-jinsei',
    url: 'https://www3.animeflv.net/anime/shin-shinka-no-mi-shiranai-uchi-ni-kachigumi-jinsei'
  },
  {
    title: 'Hikari no Ou Anime',
    type: 'Anime',
    id: 'hikari-no-ou',
    url: 'https://www3.animeflv.net/anime/hikari-no-ou'
  },
  {
    title: 'Majutsushi Orphen Hagure Tabi: Urbanrama-hen Anime',
    type: 'Anime',
    id: 'majutsushi-orphen-hagure-tabi-urbanramahen',
    url: 'https://www3.animeflv.net/anime/majutsushi-orphen-hagure-tabi-urbanramahen'
  }
]
```