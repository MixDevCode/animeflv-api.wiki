# Tipos de Datos
## AnimeFilterResults
```ts
interface AnimeFilterResults {
    previousPage: string | null // Cadena de Caracteres o Nulo
    nextPage: string | null // Cadena de Caracteres o Nulo
    foundPages: number // Número
    data: SearchAnimeData[] // Arreglo de tipo SearchAnimeData
}
```

> **Note** Para saber más acerca del atributo `data`, visite [SearchAnimeData](#searchanimedata).

## SearchAnimeData
```ts
interface SearchAnimeData {
    title: string // Cadena de Caracteres
    cover: string // Cadena de Caracteres
    synopsis: string // Cadena de Caracteres
    rating: string // Cadena de Caracteres
    id: string // Cadena de Caracteres
    type: AnimeType // Cadena de Caracteres de tipo AnimeTypes
    url: string // Cadena de Caracteres
}
```

> **Note** Para saber más acerca del atributo `type`, visite [AnimeTypes](Constants#animetypes).

## AnimeData
```ts
interface AnimeData {
    title: string // Cadena de Caracteres
    alternative_titles: string[] // Arreglo de Cadena de Caracteres
    status: AnimeStatus // Cadena de Caracteres de tipo AnimeStatuses
    rating: string // Cadena de Caracteres
    type: AnimeType // Cadena de Caracteres de tipo AnimeTypes
    cover: string // Cadena de Caracteres
    synopsis: string // Cadena de Caracteres
    genres: AnimeGenre[] // Arreglo de tipo AnimeGenres
    episodes: number // Número
    url: string // Cadena de Caracteres
}
```

> **Note** Para saber más acerca de los atributos `status`, `type` y `genres`, visite [AnimeStatuses](Constants#animestatuses), [AnimeTypes](Constants#animetypes) y [AnimeGenres](Constants#animegenres) respectivamente.

## ChapterData
```ts
interface ChapterData {
    title: string // Cadena de Caracteres
    chapter: number // Número
    cover: string // Cadena de Caracteres
    url: string // Cadena de Caracteres
}
```

## AnimeOnAirData
```ts
interface AnimeOnAirData {
    title: string // Cadena de Caracteres
    type: AnimeType // Cadena de Caracteres de tipo AnimeTypes
    id: string // // Cadena de Caracteres
    url: string // Cadena de Caracteres
}
```

> **Note** Para saber más acerca del atributo `type`, visite [AnimeTypes](Constants#animetypes).

## FilterOptions
```ts
interface FilterOptions {
    genres?: AnimeGenre[] // Arreglo de tipo AnimeGenre
    types?: AnimeType[] // Areglo de tipo AnimeType
    statuses?: AnimeStatus[] // Arreglo de tipo AnimeStatus
    order?: FilterOrder // Cadena de Caracteres de tipo FilterOrder
}
```

> **Note** Para saber más acerca de los atributos `genres`, `types`, `statuses` y `order`, visite [AnimeGenres](Constants#animegenres), [AnimeTypes](Constants#animetypes), [AnimeStatuses](Constants#animestatuses) y [FilterOrder](Constants#filterorder) respectivamente.