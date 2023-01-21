# searchAnimesByFilter(params)
La función `searchAnimesByFilter` busca en el sitio web usando los filtros determinados y devuelve un objeto con lo encontrado. El objeto tiene varios atributos, incluyendo "previousPage" y "nextPage", que indican si hay más páginas de resultados disponibles antes o después de la página actual. El atributo "foundPages" indica cuántas páginas de resultados se encontraron en total. El atributo "data" es un arreglo que contiene objetos con información detallada sobre cada anime encontrado. Cada objeto contiene información como el título, la portada, el sinopsis, la calificación, el id, el tipo y la url del anime. 

## Parámetros
|Params|Type|
|-|-|
|`opts`|FilterOptions|

> **Note** Para saber más acerca del parámetro `opts`, visite [FilterOptions](Datatypes#filteroptions).

## Ejemplos de Uso

### TypeScript
```ts
import { searchAnimesByFilter } from 'animeflv-api-ts';

searchAnimesByFilter({
    types: ["Anime"],
    genres: ["Acción", "Magia"],
    statuses: ["Finalizado"]
}).then((result) => {
    console.log(result);
});
```

### JavaScript
```js
const { searchAnimesByFilter } = require('animeflv-api-ts');

searchAnimesByFilter({
    types: ["Anime"],
    genres: ["Acción", "Magia"],
    statuses: ["Finalizado"]
}).then((result) => {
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
  nextPage: 'https://www3.animeflv.net/browse?genre%5B%5D=accion&genre%5B%5D=magia&status%5B%5D=2&type%5B%5D=tv&order=default&page=2',
  foundPages: 44,
  data: [
    {
      title: 'Arknights: Reimei Zensou',
      cover: 'https://animeflv.net/uploads/animes/covers/3712.jpg',
      synopsis: 'En la tierra de Terra, los desastres inexplicables están ocurriendo irregularmente en varios lugares. La mayoría de las personas allí viven en ciudades móviles que se han desarrollado durante un largo período de tiempo para escapar de los desastres.\n' +
        'Las piedras preciosas con una enorme energía que quedaron en la tierra después del desastr...',
      rating: '4.5',
      id: 'arknights-reimei-zensou',
      type: 'Anime',
      url: 'https://www3.animeflv.net/anime/arknights-reimei-zensou'
    },
    {
      title: 'Chainsaw Man',
      cover: 'https://animeflv.net/uploads/animes/covers/3707.jpg',
      synopsis: 'Denji es un adolescente que vive con un demonio motosierra llamado Pochita. Debido a la deuda que dejó su padre, ha estado viviendo una vida por los suelos mientras paga su deuda recolectando cadáveres de demonios con Pochita.\n' +
        'Un día, Denji es traicionado y asesinado. A medida que su conciencia se desvanece, hace un contrato con Pochita y rev...',
      rating: '4.6',
      id: 'chainsaw-man',
      type: 'Anime',
      url: 'https://www3.animeflv.net/anime/chainsaw-man'
    },
    {
      title: 'Bleach: Sennen Kessen-hen',
      cover: 'https://animeflv.net/uploads/animes/covers/3704.jpg',
      synopsis: 'Ichigo Kurosaki es un estudiante de preparatoria ordinario, hasta que su familia es atacada por un Hollow, un espíritu que corrupto que busca devorar las almas humanas. Es entonces cuando conoce a una Soul Reaper llamada Rukia Kuchiki, que resulta herida mientras protege a la familia de Ichigo del agresor. Para salvar a su familia, Ichigo acepta l...',
      rating: '4.7',
      id: 'bleach-sennen-kessenhen',
      type: 'Anime',
      url: 'https://www3.animeflv.net/anime/bleach-sennen-kessenhen'
    },
    {
      title: 'Noumin Kanren no Skill bakka Agetetara Nazeka Tsuyoku Natta.',
      cover: 'https://animeflv.net/uploads/animes/covers/3702.jpg',
      synopsis: 'Para poder vivir como un agricultor de primera categoría, Al Wayne ha estado trabajando duro en sus habilidades de agricultor y finalmente ha alcanzado el nivel máximo de su última habilidad de agricultor. Y desde el momento en que alcanzó la cima de sus habilidades campesinas, de alguna manera su vida dio un giro radical en una dirección dife...',
      rating: '3.8',
      id: 'noumin-kanren-no-skill-bakka-agetetara-nazeka-tsuyoku-natta',
      type: 'Anime',
      url: 'https://www3.animeflv.net/anime/noumin-kanren-no-skill-bakka-agetetara-nazeka-tsuyoku-natta'
    },
    {
      title: 'Muv-Luv Alternative 2nd Season',
      cover: 'https://animeflv.net/uploads/animes/covers/3693.jpg',
      synopsis: 'Segunda temporada de Muv-Luv Alternative',
      rating: '4.1',
      id: 'muvluv-alternative-2nd-season',
      type: 'Anime',
      url: 'https://www3.animeflv.net/anime/muvluv-alternative-2nd-season'
    },
    {
      title: 'Mob Psycho 100 III',
      cover: 'https://animeflv.net/uploads/animes/covers/3691.jpg',
      synopsis: 'Tercera temporada de Mob Psycho 100',
      rating: '4.7',
      id: 'mob-psycho-100-iii',
      type: 'Anime',
      url: 'https://www3.animeflv.net/anime/mob-psycho-100-iii'
    },
    {
      title: 'Shinobi no Ittoki',
      cover: 'https://animeflv.net/uploads/animes/covers/3687.jpg',
      synopsis: 'La historia sigue a Ittoki Sakuraba, que de repente se entera de que es el heredero de un largo linaje de ninjas tras sobrevivir a un ataque del clan rival Koga. Para sobrevivir, Ittoki aprende a convertirse en un ninja del clan Iga y se une al conflicto en curso.',
      rating: '4.1',
      id: 'shinobi-no-ittoki',
      type: 'Anime',
      url: 'https://www3.animeflv.net/anime/shinobi-no-ittoki'
    },
    {
      title: 'Yuusha Party wo Tsuihou sareta Beast Tamer, Saikyoushu no Nekomimi Shoujo to Deau',
      cover: 'https://animeflv.net/uploads/animes/covers/3680.jpg',
      synopsis: 'El domador de bestias Rein, que utiliza animales, era un miembro del grupo del héroe. Sin embargo, como no podía hacer nada más, no era capaz de seguir el ritmo de la batalla. “Sólo sabes jugar con animales. Estás despedido”. Rein es expulsado del grupo y ahora vive libremente como aventurero. En su viaje, conoce a una chica de una tribu d...',
      rating: '4.6',
      id: 'yuusha-party-wo-tsuihou-sareta-beast-tamer-saikyoushu-no-nekomimi-shoujo-to-deau',
      type: 'Anime',
      url: 'https://www3.animeflv.net/anime/yuusha-party-wo-tsuihou-sareta-beast-tamer-saikyoushu-no-nekomimi-shoujo-to-deau'
    },
    {
      title: 'Berserk: Ougon Jidai-hen - Memorial Edition',
      cover: 'https://animeflv.net/uploads/animes/covers/3683.jpg',
      synopsis: 'En el Reino de Midland, un mercenario llamado Guts vaga por la tierra, prefiriendo una vida de conflicto a una vida de paz. A pesar de que las probabilidades nunca están a su favor, es una fuerza imparable que vence a todo oponente, blandiendo una enorme espada más grande que él mismo. Un día, Griffith, el misterioso líder del grupo mercenario...',
      rating: '4.5',
      id: 'berserk-ougon-jidaihen-memorial-edition',
      type: 'Anime',
      url: 'https://www3.animeflv.net/anime/berserk-ougon-jidaihen-memorial-edition'
    },
    {
      title: 'Tensei shitara Ken Deshita',
      cover: 'https://animeflv.net/uploads/animes/covers/3676.jpg',
      synopsis: 'El héroe se diferencia del protagonista habitual de historias isekai por el hecho de que se reencarna en una espada.\n' +
        'Comienza su búsqueda apareciendo en medio de un bosque plagado de bestias, y se encuentra con una chica herida que huye frenéticamente por su vida.\n' +
        'Al salvarla de sus asaltantes, la pareja se conoce y la chica se presenta como ...',
      rating: '4.7',
      id: 'tensei-shitara-ken-deshita',
      type: 'Anime',
      url: 'https://www3.animeflv.net/anime/tensei-shitara-ken-deshita'
    },
    {
      title: 'Fuuto Tantei',
      cover: 'https://animeflv.net/uploads/animes/covers/3669.jpg',
      synopsis: 'En la ciudad de Fuuto, los delincuentes utilizan dispositivos similares a USB llamados “Gaia Memories” para convertirse en monstruos superpoderosos conocidos como “Dopants”, que causan estragos en la ciudad por lo demás pacífica. Sin embargo, también hay héroes que utilizan los “Gaia Memories”para luchar contra estos criminales, uno...',
      rating: '4.1',
      id: 'fuuto-tantei',
      type: 'Anime',
      url: 'https://www3.animeflv.net/anime/fuuto-tantei'
    },
    {
      title: 'Kuro no Shoukanshi',
      cover: 'https://animeflv.net/uploads/animes/covers/3658.jpg',
      synopsis: 'Kelvin es un joven que, sin saber cómo ni por qué, aparece reencarnado en un mundo nuevo. Sin embargo, antes de reencarnarse, tuvo la posibilidad de elegir las estadísticas que le gustaría tener en su nuevo mundo y elige ser invocador. Ahora, en el nuevo mundo, conoce a Melfina, una diosa, que le ayudará a abrirse camino, ¡pero lo primero es ...',
      rating: '4.5',
      id: 'kuro-no-shoukanshi',
      type: 'Anime',
      url: 'https://www3.animeflv.net/anime/kuro-no-shoukanshi'
    },
    {
      title: 'Bucchigire!',
      cover: 'https://animeflv.net/uploads/animes/covers/3657.jpg',
      synopsis: 'Un ataque al Shinsengumi por parte de una misteriosa organización de enmascarados acaba con muchos de sus miembros, pero un nuevo plan busca entre los criminales a gente apta que porte los nombres de los caídos y así poder buscar a la organización y vengarse por lo ocurrido.',
      rating: '4.1',
      id: 'bucchigire',
      type: 'Anime',
      url: 'https://www3.animeflv.net/anime/bucchigire'
    },
    {
      title: 'Hoshi no Samidare',
      cover: 'https://animeflv.net/uploads/animes/covers/3656.jpg',
      synopsis: 'Yuuhi Asamiya es un estudiante universitario cualquiera ante el cual un día aparece un lagarto que le dice que necesita su ayuda para salvar el mundo. Yuuhi descubre que ha obtenido un anillo que le otorga ciertos poderes, pero tras un primer ataque del enemigo se salva de milagro gracias a la intervención de la "princesa" de la que le hablaba el...',
      rating: '3.7',
      id: 'hoshi-no-samidare',
      type: 'Anime',
      url: 'https://www3.animeflv.net/anime/hoshi-no-samidare'
    },
    {
      title: 'Warau Arsnotoria Sun!',
      cover: 'https://animeflv.net/uploads/animes/covers/3645.jpg',
      synopsis: 'La historia se desarrolla en un internado para chicas llamado “Ashram”, donde aprenden cultura, etiqueta y magia en un ambiente agradable, con el objetivo de convertirse en “verdaderas damas”. Una de las alumnas, una chica llamada Ars Notoria, está siempre junto a Mel, una animadora que pertenece al mismo dormitorio, Petit Albert, que es c...',
      rating: '3.8',
      id: 'warau-arsnotoria-sun',
      type: 'Anime',
      url: 'https://www3.animeflv.net/anime/warau-arsnotoria-sun'
    },
    {
      title: 'Isekai Meikyuu de Harem wo',
      cover: 'https://animeflv.net/uploads/animes/covers/3647.jpg',
      synopsis: 'Luchando con la vida y la sociedad, el estudiante de secundaria Michio Kaga deambula por Internet y aterriza en un sitio web extraño. El sitio web, que presenta una serie de preguntas y un sistema basado en puntos, permite crear habilidades y destrezas para un personaje. Al completar su personaje, Kaga fue transportado a un mundo de fantasía simi...',
      rating: '4.6',
      id: 'isekai-meikyuu-de-harem-wo',
      type: 'Anime',
      url: 'https://www3.animeflv.net/anime/isekai-meikyuu-de-harem-wo'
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
      title: 'Tensei Kenja no Isekai Life: Dai-2 no Shokugyou wo Ete, Sekai Saikyou ni Narimashita',
      cover: 'https://animeflv.net/uploads/animes/covers/3640.jpg',
      synopsis: 'Yuji Sano, empleado de una empresa explotadora, es convocado a otro mundo mientras termina su trabajo en casa. Su profesión en el otro mundo, domador de monstruos, se considera un trabajo que dificulta el convertirse en aventurero. Sin embargo, gracias a unos slimes que conoció y que leyeron varios libros mágicos, obtuvo poderes mágicos y una s...',
      rating: '4.1',
      id: 'tensei-kenja-no-isekai-life-dai2-no-shokugyou-wo-ete-sekai-saikyou-ni-narimashita',
      type: 'Anime',
      url: 'https://www3.animeflv.net/anime/tensei-kenja-no-isekai-life-dai2-no-shokugyou-wo-ete-sekai-saikyou-ni-narimashita'
    },
    {
      title: 'Lycoris Recoil',
      cover: 'https://animeflv.net/uploads/animes/covers/3633.jpg',
      synopsis: '“LycoReco” es un café con un toque tradicional japonés ubicado en el centro de Tokio. ¡Pero el delicioso café y azucarados postres no son los únicos pedidos que acepta este café! Desde la entrega de paquetes, las recogidas y devoluciones en las solitarias calles nocturnas ¡¿Hasta zombis y exterminio de monstruos gigantes...?! Cualquiera...',
      rating: '4.6',
      id: 'lycoris-recoil',
      type: 'Anime',
      url: 'https://www3.animeflv.net/anime/lycoris-recoil'
    },
    {
      title: 'Utawarerumono: Futari no Hakuoro',
      cover: 'https://animeflv.net/uploads/animes/covers/3634.jpg',
      synopsis: 'El caos se ha apoderado de la tierra en Mask of Truth, ya que un general conspirador se ha apoderado ilegalmente del trono del poderoso Imperio Yamato. Los únicos que se interponen en su camino son un par de caras conocidas que deben reunir a diferentes reinos y luchar contra el poderoso ejército imperial. Te espera una experiencia de novela visu...',
      rating: '4.2',
      id: 'utawarerumono-futari-no-hakuoro',
      type: 'Anime',
      url: 'https://www3.animeflv.net/anime/utawarerumono-futari-no-hakuoro'
    },
    {
      title: 'Shin Ikkitousen',
      cover: 'https://animeflv.net/uploads/animes/covers/3626.jpg',
      synopsis: 'Sellados en joyas antiguas están los espíritus de los héroes que intentaron y fracasaron en unir a China en la era de los Tres Reinos. Estas joyas se han esparcido por todo Japón y tienen el poder de sacar todo el potencial de quienes las hereden. Sin embargo, esos propietarios, conocidos como Toushi, están poseídos por un insaciable apetito ...',
      rating: '4.2',
      id: 'shin-ikkitousen',
      type: 'Anime',
      url: 'https://www3.animeflv.net/anime/shin-ikkitousen'
    },
    {
      title: 'Kono Healer, Mendokusai',
      cover: 'https://animeflv.net/uploads/animes/covers/3622.jpg',
      synopsis: 'Una historia de aventuras donde dos peculiares personas acaban formando equipo: el espadachín inútil Arvin y la elfa oscura Karla, una sanadora bastante sarcástica con mejores dotes para dar a los demás donde duele con su sarcasmo que para sanarlos.',
      rating: '3.5',
      id: 'kono-healer-mendokusai',
      type: 'Anime',
      url: 'https://www3.animeflv.net/anime/kono-healer-mendokusai'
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
      title: 'Gaikotsu Kishi-sama, Tadaima Isekai e Odekakechuu',
      cover: 'https://animeflv.net/uploads/animes/covers/3607.jpg',
      synopsis: 'Cuando Arc despierta, descubre que lo han transportado a otro mundo en el cuerpo del personaje con el que estaba jugando en un MMO. Aunque por fuera parece una armadura completa, en su interior no hay más que un esqueleto, así que es el Caballero Esqueleto. Si se descubriera su identidad lo confundirían con un monstruo ¡y le darían caza! Por e...',
      rating: '4.6',
      id: 'gaikotsu-kishisama-tadaima-isekai-e-odekakechuu',
      type: 'Anime',
      url: 'https://www3.animeflv.net/anime/gaikotsu-kishisama-tadaima-isekai-e-odekakechuu'
    }
  ]
}
```

