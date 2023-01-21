# getAnimeInfo(params)
La función `getAnimeInfo` busca en la web y devuelve un objeto con información detallada del anime especificado por el parámetro `id`. Este objeto contiene información como el título, títulos alternativos, estado, rating, tipo, portada, sinopsis, géneros, episodios, y url. Esta función es útil para obtener información detallada sobre un anime específico, y puede ser utilizada después de utilizar las funciones de búsqueda ([searchAnime](Functions-SearchAnime), [searchAnimesByFilter](Functions-SearchAnimesByFilter) y [searchAnimesBySpecificURL](Functions-SearchAnimesBySpecificURL)) para obtener el id del anime deseado.

## Parámetros
|Params|Type|
|-|-|
|`url`|string|

> **Note** También se puede remover `https://www3.animeflv.net/anime/` de un link para obtener el id.

## Ejemplos de Uso

### TypeScript
```ts
import { getAnimeInfo } from 'animeflv-api-ts';

getAnimeInfo("overlord").then((result) => {
    console.log(result);
});
```
### JavaScript
```js
const { getAnimeInfo } = require('animeflv-api-ts');

getAnimeInfo("overlord").then((result) => {
    console.log(result);
});
```

## Respuesta
Devuelve un JSON de tipo [AnimeData](Datatypes#animedata).

> **Note** En caso de error, devuelve `null`.

Ejemplo:

```js
{
  title: 'Overlord',
  alternative_titles: [],
  status: 'Finalizado',
  rating: '4.8',
  type: 'Anime',
  cover: 'https://animeflv.net/uploads/animes/covers/2105.jpg',
  synopsis: 'La historia da comienzo cuando Yggdrasil, un popular juego online, es cerrado un día sin previo aviso. Sin embargo, el protagonista, Momonga, decide no salir del juego. Momonga así se transforma y se convierte en “el mago más poderoso”. El mundo sigue cambiando con él dentro, y los NPCs comienzan a sentir emociones. Sin familia, amigos ni lugar en la sociedad, Momonga tendrá que luchar por adaptarse al nuevo mundo en el que se ha convertido el juego.',        
  genres: [
    'Acción',
    'Aventuras',
    'Fantasía',
    'Juegos',
    'Magia',
    'Sobrenatural'
  ],
  episodes: 13,
  url: 'https://www3.animeflv.net/anime/overlord'
}
```

