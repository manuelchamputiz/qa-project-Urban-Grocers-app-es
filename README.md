# Urban Grocers – Automatización de pruebas de API

Proyecto de automatización de pruebas para la API de la aplicación **Urban Grocers**, realizado en el bootcamp de QA Engineering de TripleTen.

## Descripción

Se automatizaron **9 casos de prueba** para el campo `name` al crear un kit de productos (endpoint `POST /api/v1/kits`). Las pruebas cubren valores límite, casos positivos y casos negativos.

Antes de cada prueba se crea un usuario nuevo (`POST /api/v1/users/`) para obtener su `authToken` y usarlo en la creación del kit.

## Casos de prueba

| # | Valor de `name` | Resultado esperado |
|---|---|---|
| 1 | 1 carácter (`"a"`) | 201 Created |
| 2 | 511 caracteres | 201 Created |
| 3 | Cadena vacía (`""`) | 400 Bad Request |
| 4 | 512 caracteres | 400 Bad Request |
| 5 | Caracteres especiales (`"№%@",`) | 201 Created |
| 6 | Con espacios (`" A Aaa "`) | 201 Created |
| 7 | Números como texto (`"123"`) | 201 Created |
| 8 | Sin el campo `name` | 400 Bad Request |
| 9 | Tipo de dato número (`123`) | 400 Bad Request |

En los casos positivos también se verifica que el `name` de la respuesta sea igual al enviado.

## Estructura del proyecto

| Archivo | Contenido |
|---|---|
| `configuration.py` | URL del servidor y rutas de la API |
| `data.py` | Cuerpos (payloads) de las solicitudes |
| `sender_stand_request.py` | Funciones que envían las solicitudes (crear usuario y crear kit) |
| `create_kit_name_kit_test.py` | Los 9 casos de prueba |

## Tecnologías y técnicas utilizadas

- Python 3
- Pytest
- Requests
- Análisis de valores límite
- Partición de equivalencia
- Documentación de la API con apiDoc

## Cómo ejecutar las pruebas

1. Instalar dependencias:

```bash
pip install pytest requests
```

2. Actualizar `URL_SERVICE` en `configuration.py` con la URL de un servidor activo de Urban Grocers. El servidor de TripleTen es temporal y cambia en cada sesión.

3. Ejecutar las pruebas:

```bash
pytest create_kit_name_kit_test.py -v
```

## Autor

Manuel Champutiz – [LinkedIn](https://www.linkedin.com/in/manuel-champutiz-885a87351) · [GitHub](https://github.com/manuelchamputiz)
