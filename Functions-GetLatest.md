# getLatest()

La función `getLatest` busca en el sitio web y devuelve un arreglo con los últimos episodios subidos. Cada objeto en el arreglo contiene información como el título, el capítulo, la portada, y la url del episodio. Estos objetos están ordenados de manera cronológica, los últimos episodios estarán en la parte superior del arreglo.

## Ejemplos de Uso

### TypeScript
```ts
import { getLatest } from 'animeflv-api-ts';

getLatest().then((result) => {
    console.log(result);
});
```
### JavaScript
```js
const { getLatest } = require('animeflv-api-ts');

getLatest().then((result) => {
    console.log(result);
});
```

## Respuesta
Devuelve un JSON de tipo [ChapterData](Datatypes#chapterdata).

> **Note** En caso de error, devuelve `null`.

```js
[
  {
    title: 'Otonari no Tenshi-sama ni Itsunomanika Dame Ningen ni Sareteita Ken',
    chapter: 3,
    cover: 'https://animeflv.net/uploads/animes/thumbs/3735.jpg',
    url: 'https://www3.animeflv.net/ver/otonari-no-tenshisama-ni-itsunomanika-dame-ningen-ni-sareteita-ken-3'
  },
  {
    title: 'Kaiko sareta Ankoku Heishi (30-dai) no Slow na Second Life',
    chapter: 3,
    cover: 'https://animeflv.net/uploads/animes/thumbs/3743.jpg',
    url: 'https://www3.animeflv.net/ver/kaiko-sareta-ankoku-heishi-30dai-no-slow-na-second-life-3'
  },
  {
    title: 'Mairimashita! Iruma-kun 3rd Season',
    chapter: 15,
    cover: 'https://animeflv.net/uploads/animes/thumbs/3699.jpg',
    url: 'https://www3.animeflv.net/ver/mairimashita-irumakun-3rd-season-15'
  },
  {
    title: 'Boku no Hero Academia 6th Season',
    chapter: 16,
    cover: 'https://animeflv.net/uploads/animes/thumbs/3678.jpg',
    url: 'https://www3.animeflv.net/ver/boku-no-hero-academia-6th-season-16'
  },
  {
    title: 'Shadowverse Flame',
    chapter: 41,
    cover: 'https://animeflv.net/uploads/animes/thumbs/3590.jpg',
    url: 'https://www3.animeflv.net/ver/shadowverse-flame-41'
  },
  {
    title: 'Tsundere Akuyaku Reijou Liselotte to Jikkyou no Endou-kun to Kaisetsu no Kobayashi-san',
    chapter: 3,
    cover: 'https://animeflv.net/uploads/animes/thumbs/3734.jpg',
    url: 'https://www3.animeflv.net/ver/tsundere-akuyaku-reijou-liselotte-to-jikkyou-no-endoukun-to-kaisetsu-no-kobayashisan-3'
  },
  {
    title: 'Ars no Kyojuu',
    chapter: 3,
    cover: 'https://animeflv.net/uploads/animes/thumbs/3733.jpg',
    url: 'https://www3.animeflv.net/ver/ars-no-kyojuu-3'
  },
  {
    title: 'Shin Shinka no Mi: Shiranai Uchi ni Kachigumi Jinsei',
    chapter: 2,
    cover: 'https://animeflv.net/uploads/animes/thumbs/3761.jpg',
    url: 'https://www3.animeflv.net/ver/shin-shinka-no-mi-shiranai-uchi-ni-kachigumi-jinsei-2'
  },
  {
    title: 'Buddy Daddies',
    chapter: 3,
    cover: 'https://animeflv.net/uploads/animes/thumbs/3732.jpg',
    url: 'https://www3.animeflv.net/ver/buddy-daddies-3'
  },
  {
    title: 'Isekai Nonbiri Nouka',
    chapter: 3,
    cover: 'https://animeflv.net/uploads/animes/thumbs/3731.jpg',
    url: 'https://www3.animeflv.net/ver/isekai-nonbiri-nouka-3'
  },
  {
    title: 'The Legend of Heroes: Sen no Kiseki - Northern War',
    chapter: 3,
    cover: 'https://animeflv.net/uploads/animes/thumbs/3729.jpg',
    url: 'https://www3.animeflv.net/ver/the-legend-of-heroes-sen-no-kiseki-northern-war-3'
  },
  {
    title: 'Nijiyon Animation',
    chapter: 3,
    cover: 'https://animeflv.net/uploads/animes/thumbs/3730.jpg',
    url: 'https://www3.animeflv.net/ver/nijiyon-animation-3'
  },
  {
    title: 'Sugar Apple Fairy Tale',
    chapter: 3,
    cover: 'https://animeflv.net/uploads/animes/thumbs/3728.jpg',
    url: 'https://www3.animeflv.net/ver/sugar-apple-fairy-tale-3'
  },
  {
    title: 'Urusei Yatsura (2022)',
    chapter: 14,
    cover: 'https://animeflv.net/uploads/animes/thumbs/3709.jpg',
    url: 'https://www3.animeflv.net/ver/urusei-yatsura-2022-14'
  },
  {
    title: 'Hyouken no Majutsushi ga Sekai wo Suberu',
    chapter: 3,
    cover: 'https://animeflv.net/uploads/animes/thumbs/3727.jpg',
    url: 'https://www3.animeflv.net/ver/hyouken-no-majutsushi-ga-sekai-wo-suberu-3'
  },
  {
    title: 'KanColle: Itsuka Ano Umi de',
    chapter: 6,
    cover: 'https://animeflv.net/uploads/animes/thumbs/3713.jpg',
    url: 'https://www3.animeflv.net/ver/kancolle-itsuka-ano-umi-de-6'
  },
  {
    title: 'Oniichan wa Oshimai!',
    chapter: 3,
    cover: 'https://animeflv.net/uploads/animes/thumbs/3725.jpg',
    url: 'https://www3.animeflv.net/ver/oniichan-wa-oshimai-3'
  },
  {
    title: 'Inu ni Nattara Suki na Hito ni Hirowareta.',
    chapter: 3,
    cover: 'https://animeflv.net/uploads/animes/thumbs/3723.jpg',
    url: 'https://www3.animeflv.net/ver/inu-ni-nattara-suki-na-hito-ni-hirowareta-3'
  },
  {
    title: 'Spy Kyoushitsu',
    chapter: 3,
    cover: 'https://animeflv.net/uploads/animes/thumbs/3726.jpg',
    url: 'https://www3.animeflv.net/ver/spy-kyoushitsu-3'
  },
  {
    title: 'Dungeon ni Deai wo Motomeru no wa Machigatteiru Darou ka IV',
    chapter: 14,
    cover: 'https://animeflv.net/uploads/animes/thumbs/3667.jpg',
    url: 'https://www3.animeflv.net/ver/dungeon-ni-deai-wo-motomeru-no-wa-machigatteiru-darou-ka-iv-shin-shou-meikyuuhen-14'
  }
]
```