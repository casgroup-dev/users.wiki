Los endpoints a la fecha son:

| Método | Endpoint | Descripción | ¿Requiere autorización? |
| :----: | :------: | :---------: | :---------------------: |
| POST | `/api/auth/login` | Valida credenciales de usuario y retorna un token si el usuario es logueado exitosamente | :x: |
| GET | `/api/auth/:token` | Valida un token | :x: |
| POST | `/api/companies/` | Crea una instancia del esquema `Company` en la DB | :heavy_check_mark: |
| GET | `/api/companies/` | Consulta todas las instancias de `Company` en la DB | :heavy_check_mark: |
| GET | `/api/companies/:businessName` | Retorna la instancia de `Company` que posea como razón social `businessName`| :heavy_check_mark: |
| PUT | `/api/companies/:businessName`| Edita al proveedor con razón social `businessName` | :heavy_check_mark: |
| DELETE | `/api/companies/:businessName` | Elimina al proveedor con razón social `businessName`| :heavy_check_mark: |
| GET | `/api/industries/` | Consulta todos los rubros disponibles | :heavy_check_mark: |
| POST | `/api/shadow/users/` | Crea un `shadowUser` en el sistema | :heavy_check_mark: |
| GET | `/api/shadow/users/:email`| Consulta por el `shadowUser` con email `email` | :x: |
| POST | `/api/users/`| Crea un usuario | :heavy_check_mark: |
| GET | `/api/users/:email` | Obtiene información de usuario con email `email`| :heavy_check_mark: |

