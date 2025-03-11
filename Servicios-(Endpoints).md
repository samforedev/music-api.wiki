
#### Crear un artista 
Crea un nuevo artista en la base de datos.  

Method: **POST**  
**URL**
```
{baseUrl}/api/v1/artists
```

---
**Body**
``` json
{
    "name": "<string>",
    "alias": "<string>",
    "birthDate": "<Date>",
    "deathDate": "<Date>",
    "instruments": [
        "<string>"
    ],
    "role": "tring",
    "isAlive": false,
    "nationality": "<string>",
    "artistKey": "<string>"
}
```

---
**Response**
```json
{
    "status": true,
    "message": "<string>",
    "data": "Artist Id"
}
```
---
**Error Response**
```json
{
    "status": false,
    "message": "<string>",
    "data": null
}
```

#### Obtener todos los artistas
Obtiene una lista de artistas con paginacion.

Method: **GET**  
**URL**  
```
{baseUrl}/api/v1/artists
```
