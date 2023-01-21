# searchAnime(params)
La función `searchAnime` busca en el sitio web y devuelve un objeto con lo encontrado. El objeto tiene varios atributos, incluyendo "previousPage" y "nextPage", que indican si hay más páginas de resultados disponibles antes o después de la página actual. El atributo "foundPages" indica cuántas páginas de resultados se encontraron en total. El atributo "data" es un arreglo que contiene objetos con información detallada sobre cada anime encontrado. Cada objeto contiene información como el título, la portada, el sinopsis, la calificación, el id, el tipo y la url del anime. 

## Parámetros
|Params|Type|
|-|-|
|`query`|string|

## Ejemplos de Uso

### TypeScript
```ts
import { searchAnime } from 'animeflv-api-ts';

searchAnime("Overlord").then((result) => {
    console.log(result);
});
```
### JavaScript
```js
const { searchAnime } = require('animeflv-api-ts');

searchAnime("Overlord").then((result) => {
    console.log(result);
});
```

## Respuesta
Devuelve un JSON de tipo [AnimeFilterResults](Datatypes#animefilterresults).

> **Note** En caso de error, devuelve `null`.

Ejemplo:

```js
{
  previousPage: null,
  nextPage: null,
  foundPages: 1,
  data: [
    {
      title: 'Overlord II',
      cover: 'https://animeflv.net/uploads/animes/covers/2856.jpg',
      synopsis: 'Segunda temporada de Overlord.',
      rating: '4.7',
      id: 'overlord-ii',
      type: 'Anime',
      url: 'https://www3.animeflv.net/anime/overlord-ii'
    },
    {
      title: 'Overlord IV',
      cover: 'https://animeflv.net/uploads/animes/covers/3641.jpg',
      synopsis: 'Cuarta temporada de Overlord',
      rating: '4.8',
      id: 'overlord-iv',
      type: 'Anime',
      url: 'https://www3.animeflv.net/anime/overlord-iv'
    },
    {
      title: 'Overlord',
      cover: 'https://animeflv.net/uploads/animes/covers/2105.jpg',
      synopsis: 'La historia da comienzo cuando Yggdrasil, un popular juego online, es cerrado un día sin previo aviso. Sin embargo, el protagonista, Momonga, decide no salir del juego. Momonga así se transforma y se convierte en “el mago más poderoso”. El mundo sigue cambiando con él dentro, y los NPCs comienzan a sentir emo...',
      rating: '4.8',
      id: 'overlord',
      type: 'Anime',
      url: 'https://www3.animeflv.net/anime/overlord'
    },
    {
      title: 'Overlord Specials',
      cover: 'https://animeflv.net/uploads/animes/covers/2152.jpg',
      synopsis: 'Especiales',
      rating: '4.7',
      id: 'overlord-specials',
      type: 'OVA',
      url: 'https://www3.animeflv.net/anime/overlord-specials'
    },
    {
      title: 'Overlord III',
      cover: 'https://animeflv.net/uploads/animes/covers/2991.jpg',
      synopsis: 'Tercera temporada de Overlord.',
      rating: '4.7',
      id: 'overlord-iii',
      type: 'Anime',
      url: 'https://www3.animeflv.net/anime/overlord-iii'
    }
  ]
}
```

