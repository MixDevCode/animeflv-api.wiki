# searchAnimesBySpecificURL(params)
La función `searchAnimesBySpecificURL` busca en el sitio web usando la url determinada y devuelve un objeto con lo encontrado. El objeto tiene varios atributos, incluyendo "previousPage" y "nextPage", que indican si hay más páginas de resultados disponibles antes o después de la página actual. El atributo "foundPages" indica cuántas páginas de resultados se encontraron en total. El atributo "data" es un arreglo que contiene objetos con información detallada sobre cada anime encontrado. Cada objeto contiene información como el título, la portada, el sinopsis, la calificación, el id, el tipo y la url del anime. 

## Parámetros
|Params|Type|
|-|-|
|`url`|string|

## Ejemplos de Uso

### TypeScript
```ts
import { searchAnimesBySpecificURL } from 'animeflv-api-ts';

searchAnimesBySpecificURL("https://www3.animeflv.net/browse?page=7").then((result) => {
    console.log(result);
});
```

### JavaScript
```js
const { searchAnimesBySpecificURL } = require('animeflv-api-ts');

searchAnimesBySpecificURL("https://www3.animeflv.net/browse?page=7").then((result) => {
    console.log(result);
});
```

## Respuesta
Devuelve un JSON de tipo [AnimeFilterResults](Datatypes#animefilterresults).

> **Note** En caso de error, devuelve `null`.

Ejemplo:

```js
{
  previousPage: 'https://www3.animeflv.net/browse?page=6',
  nextPage: 'https://www3.animeflv.net/browse?page=8',
  foundPages: 154,
  data: [
    {
      title: 'Ao Ashi',
      cover: 'https://animeflv.net/uploads/animes/covers/3616.jpg',
      synopsis: 'Ashito Aoi, un estudiante de tercer año de preparatoria de Ehime, conoce a Tatsuya Fukuda, un entrenador de la “Liga Juvenil J”. A pesar de que todavía es brusco, Ashito tiene un potencial tan asombroso que el entrenador Fukuda lo invita a participar en las pruebas de su equipo en Tokio. Empieza a desarrollarse la historia del chico que revol...',
      rating: '4.6',
      id: 'ao-ashi',
      type: 'Anime',
      url: 'https://www3.animeflv.net/anime/ao-ashi'
    },
    {
      title: 'Yatogame-chan Kansatsu Nikki 4th Season',
      cover: 'https://animeflv.net/uploads/animes/covers/3617.jpg',
      synopsis: 'Cuarta temporada de Yatogame-chan Kansatsu Nikki',
      rating: '4.2',
      id: 'yatogamechan-kansatsu-nikki-4th-season',
      type: 'Anime',
      url: 'https://www3.animeflv.net/anime/yatogamechan-kansatsu-nikki-4th-season'
    },
    {
      title: 'Kingdom 4th Season',
      cover: 'https://animeflv.net/uploads/animes/covers/3621.jpg',
      synopsis: 'Cuarta temporada de Kingdom ',
      rating: '4.7',
      id: 'kingdom-4th-season',
      type: 'Anime',
      url: 'https://www3.animeflv.net/anime/kingdom-4th-season'
    },
    {
      title: 'Spy x Family',
      cover: 'https://animeflv.net/uploads/animes/covers/3618.jpg',
      synopsis: 'Todo el mundo tiene una parte de sí mismos que no puede mostrar a los demás.\n' +
        'En una era en la que las naciones de todo el mundo se encuentran involucradas en una feroz guerra de información a puerta cerrada, Ostania y Westalis llevan décadas en guerra fría.\n' +
        'La División de Inteligencia de Westalis (WISE) envía a su mejor espía, "T...',
      rating: '4.8',
      id: 'spy-x-family',
      type: 'Anime',
      url: 'https://www3.animeflv.net/anime/spy-x-family'
    },
    {
      title: 'Jantama Pong☆',
      cover: 'https://animeflv.net/uploads/animes/covers/3614.jpg',
      synopsis: '',
      rating: '4.3',
      id: 'jantama-pong',
      type: 'Anime',
      url: 'https://www3.animeflv.net/anime/jantama-pong'
    },
    {
      title: 'Dance Dance Danseur',
      cover: 'https://animeflv.net/uploads/animes/covers/3615.jpg',
      synopsis: 'Junpei es un joven que siempre quiso practicar ballet, pero la vida (y el hecho de ser un chico) se lo impide. Hasta que conoce a Miyako y cambia todo.',
      rating: '4.4',
      id: 'dance-dance-danseur',
      type: 'Anime',
      url: 'https://www3.animeflv.net/anime/dance-dance-danseur'
    },
    {
      title: 'Koi wa Sekai Seifuku no Ato de',
      cover: 'https://animeflv.net/uploads/animes/covers/3612.jpg',
      synopsis: 'A los ojos del público, Fudou Aikawa y Desumi Magahara son enemigos jurados que no tienen nada en común. Fudou, también conocido como “Gelato Rojo”, es el líder del escuadrón de héroes “Gelato 5”, cuya misión es lograr la paz mundial. Por otro lado, Desumi es la líder de los súbditos de “Gecko”, una organización de villanos qu...',
      rating: '4.7',
      id: 'koi-wa-sekai-seifuku-no-ato-de',
      type: 'Anime',
      url: 'https://www3.animeflv.net/anime/koi-wa-sekai-seifuku-no-ato-de'
    },
    {
      title: 'Kaguya-sama wa Kokurasetai: Ultra Romantic',
      cover: 'https://animeflv.net/uploads/animes/covers/3613.jpg',
      synopsis: 'Tercera temporada de Kaguya-sama wa Kokurasetai',
      rating: '4.8',
      id: 'kaguyasama-wa-kokurasetai-ultra-romantic',
      type: 'Anime',
      url: 'https://www3.animeflv.net/anime/kaguyasama-wa-kokurasetai-ultra-romantic'
    },
    {
      title: 'Date A Live IV',
      cover: 'https://animeflv.net/uploads/animes/covers/3611.jpg',
      synopsis: 'Cuarta temporada de Date A Live',
      rating: '4.7',
      id: 'date-a-live-iv',
      type: 'Anime',
      url: 'https://www3.animeflv.net/anime/date-a-live-iv'
    },
    {
      title: 'Machikado Mazoku: 2-choume',
      cover: 'https://animeflv.net/uploads/animes/covers/3610.jpg',
      synopsis: 'Segunda temporada de Machikado Mazoku',
      rating: '4.7',
      id: 'machikado-mazoku-2choume',
      type: 'Anime',
      url: 'https://www3.animeflv.net/anime/machikado-mazoku-2choume'
    },
    {
      title: 'Shachiku-san wa Youjo Yuurei ni Iyasaretai.',
      cover: 'https://animeflv.net/uploads/animes/covers/3606.jpg',
      synopsis: 'Fushihara es una mujer a la que explotan en su compañía, que un día comienza a escuchar una misteriosa voz que le dice que se vaya. La voz es de Yurei, una pequeña fantasma que quiere que Fushihara se vaya a casa preocupada por su salud, pero produce el efecto contrario: Fushihara no se quiere ir porque Yurei es una pequeña fantasma adorable.',
      rating: '4.5',
      id: 'shachikusan-wa-youjo-yuurei-ni-iyasaretai',
      type: 'Anime',
      url: 'https://www3.animeflv.net/anime/shachikusan-wa-youjo-yuurei-ni-iyasaretai'
    },
    {
      title: 'Gaikotsu Kishi-sama, Tadaima Isekai e Odekakechuu',
      cover: 'https://animeflv.net/uploads/animes/covers/3607.jpg',
      synopsis: 'Cuando Arc despierta, descubre que lo han transportado a otro mundo en el cuerpo del personaje con el que estaba jugando en un MMO. Aunque por fuera parece una armadura completa, en su interior no hay más que un esqueleto, así que es el Caballero Esqueleto. Si se descubriera su identidad lo confundirían con un monstruo ¡y le darían caza! Por e...',
      rating: '4.6',
      id: 'gaikotsu-kishisama-tadaima-isekai-e-odekakechuu',
      type: 'Anime',
      url: 'https://www3.animeflv.net/anime/gaikotsu-kishisama-tadaima-isekai-e-odekakechuu'
    },
    {
      title: 'Heroine Tarumono! Kiraware Heroine to Naisho no Oshigoto',
      cover: 'https://animeflv.net/uploads/animes/covers/3608.jpg',
      synopsis: '¿Hasta dónde llegarías por perseguir tu sueño? Para Hiyori Suzumi esto significó abandonar su pequeño pueblo rural y cambiarlo por la bulliciosa Tokio para así asistir al Instituto Sakuragaoka y formar parte de su equipo de atletismo. Pero entre ser mánager de una pareja de idols de su edad que están en formación, el atletismo y las amist...',
      rating: '4.4',
      id: 'heroine-tarumono-kiraware-heroine-to-naisho-no-oshigoto',
      type: 'Anime',
      url: 'https://www3.animeflv.net/anime/heroine-tarumono-kiraware-heroine-to-naisho-no-oshigoto'
    },
    {
      title: 'Mahoutsukai Reimeiki',
      cover: 'https://animeflv.net/uploads/animes/covers/3609.jpg',
      synopsis: 'La guerra que se libró entre la Iglesia y las Brujas durante cinco siglos finalmente terminó en paz, pero hace unos pocos años. Sin embargo, enclavado en los lugares sombríos del mundo, las brasas de ese antiguo conflicto aún arden. Un estudiante problemático llamado Sable, que asiste a la Real Academia de Magia del Reino de Wenias, no tiene ...',
      rating: '4.2',
      id: 'mahoutsukai-reimeiki',
      type: 'Anime',
      url: 'https://www3.animeflv.net/anime/mahoutsukai-reimeiki'
    },
    {
      title: 'Komi-san wa, Comyushou desu. 2nd Season',
      cover: 'https://animeflv.net/uploads/animes/covers/3605.jpg',
      synopsis: 'Segunda temporada de Komi-san wa, Comyushou desu.',
      rating: '4.6',
      id: 'komisan-wa-comyushou-desu-2nd-season',
      type: 'Anime',
      url: 'https://www3.animeflv.net/anime/komisan-wa-comyushou-desu-2nd-season'
    },
    {
      title: 'Tate no Yuusha no Nariagari Season 2',
      cover: 'https://animeflv.net/uploads/animes/covers/3601.jpg',
      synopsis: 'Segunda temporada de Tate no Yuusha no Nariagari',
      rating: '4.4',
      id: 'tate-no-yuusha-no-nariagari-season-2',
      type: 'Anime',
      url: 'https://www3.animeflv.net/anime/tate-no-yuusha-no-nariagari-season-2'
    },
    {
      title: 'Deaimon',
      cover: 'https://animeflv.net/uploads/animes/covers/3604.jpg',
      synopsis: 'Tras recibir la noticia de que su padre ha caído enfermo y ha tenido que ir al hospital, Nagomu, el hijo pródigo de una familia de confiteros de Kioto, regresa a su hogar tras 10 años para hacerse cargo del negocio familiar. Nagomu está preparado para ello, pero cuando llega le piden que se convierta en la figura paterna de Itsuka, una chica qu...',
      rating: '4.6',
      id: 'deaimon',
      type: 'Anime',
      url: 'https://www3.animeflv.net/anime/deaimon'
    },
    {
      title: 'Shijou Saikyou no Daimaou, Murabito A ni Tensei suru',
      cover: 'https://animeflv.net/uploads/animes/covers/3600.jpg',
      synopsis: 'El más poderoso Señor Demonio de la historia, Varvatos, sentía que ya había conseguido todo lo que podía como rey. Debido a lo poderoso que era, se había quedado completamente solo y anhelaba una vida más sencilla. Unos milenios más tarde renace como Ard Meteor, un simple aldeano, pero en este futuro en el que ha renacido la civilización m...',
      rating: '4.3',
      id: 'shijou-saikyou-no-daimaou-murabito-a-ni-tensei-suru',
      type: 'Anime',
      url: 'https://www3.animeflv.net/anime/shijou-saikyou-no-daimaou-murabito-a-ni-tensei-suru'
    },
    {
      title: 'RPG Fudousan',
      cover: 'https://animeflv.net/uploads/animes/covers/3602.jpg',
      synopsis: '¿Necesitas una casa? ¡Pues no busques más, que en la Inmobiliaria RPG te ayudarán! Ya hace quince años que el señor demonio fue eliminado y la paz inunda el mundo, con lo que Kotone, entre muchas otras personas, tuvieron que acudir a esta inmobiliaria a buscar un sitio en el que vivir. No te preocupes, aquí encontrarán lo que buscas, pero p...',
      rating: '4.1',
      id: 'rpg-fudousan',
      type: 'Anime',
      url: 'https://www3.animeflv.net/anime/rpg-fudousan'
    },
    {
      title: "Birdie Wing: Golf Girls' Story",
      cover: 'https://animeflv.net/uploads/animes/covers/3603.jpg',
      synopsis: 'La historia se centra en dos jóvenes golfistas llamadas Eve y Aoi Amawashi. Las dos proceden de entornos completamente diferentes y tienen estilos de juego totalmente opuestos, y juntas sacudirán el mundo del golf.',
      rating: '4.2',
      id: 'birdie-wing-golf-girls-story',
      type: 'Anime',
      url: 'https://www3.animeflv.net/anime/birdie-wing-golf-girls-story'
    },
    {
      title: 'Tomodachi Game',
      cover: 'https://animeflv.net/uploads/animes/covers/3597.jpg',
      synopsis: 'Katagiri Yuuichi cree que los amigos son más importantes que el dinero, pero también conoce las dificultades de no tener suficientes fondos. Se esfuerza por ahorrar para poder ir al viaje del instituto, porque ha prometido a sus cuatro mejores amigos que irán todos juntos. Sin embargo, después de reunir todo el dinero de la clase, ¡se lo roban...',
      rating: '4.6',
      id: 'tomodachi-game',
      type: 'Anime',
      url: 'https://www3.animeflv.net/anime/tomodachi-game'
    },
    {
      title: "Boku no Hero Academia the Movie 3: World Heroes' Mission",
      cover: 'https://animeflv.net/uploads/animes/covers/3599.jpg',
      synopsis: '',
      rating: '0.0',
      id: 'boku-no-hero-academia-the-movie-3-world-heroes-mission',
      type: 'Película',
      url: 'https://www3.animeflv.net/anime/boku-no-hero-academia-the-movie-3-world-heroes-mission'
    },
    {
      title: 'Yuusha, Yamemasu',
      cover: 'https://animeflv.net/uploads/animes/covers/3598.jpg',
      synopsis: 'Después de salvar el mundo, el héroe más fuerte, Leo, se convirtió en alguien que no es querido en el pacífico mundo humano. Era demasiado fuerte. Exiliado, busca un trabajo en el Ejército del Rey Demonio, al que había derrotado y que necesita ser reconstruido. El Ejército tenía muchos problemas: demasiado trabajo, problemas financieros, e...',
      rating: '4.6',
      id: 'yuusha-yamemasu',
      type: 'Anime',
      url: 'https://www3.animeflv.net/anime/yuusha-yamemasu'
    },
    {
      title: 'Healer Girl',
      cover: 'https://animeflv.net/uploads/animes/covers/3596.jpg',
      synopsis: 'La historia se sitúa en un mundo en el que predominan tres escuelas de medicina: La medicina occidental, la oriental y la “medicina vocal”. La curación de enfermedades y lesiones mediante canciones es una técnica especial que no solo mejora la salud metal de los pacientes, sino también la salud mental de los médicos. Estos “sanadores” ...',
      rating: '4.1',
      id: 'healer-girl',
      type: 'Anime',
      url: 'https://www3.animeflv.net/anime/healer-girl'
    }
  ]
}
```

