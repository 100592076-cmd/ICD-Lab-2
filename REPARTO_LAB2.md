# Lab 2 – Reparto de milestones

Seis milestones (M2–M7) entre cuatro personas. Cada uno hace milestones completos y la carga de trabajo es similar: los ligeros van por parejas y los pesados, solos.

| Persona | Milestones | Carga |
|---|---|---|
| **A** | **M2 + M3** | Contar entradas por país (M3 = M2 con filtro de países). Además, la función `parse_query`, que usan todos (ver abajo). |
| **B** | **M4 + M7** | M4: contar usuarios por grupos de edad. M7: leer el CSV y validar `user_ID` y `access_token`, y llamar a M6. |
| **C** | **M5** | Filtrar usuarios por los 4 campos combinables y mostrar el total y los 100 primeros. |
| **D** | **M6** | Control de errores de M5: países, géneros, meses, edades y campos no válidos, con todos los errores juntos y código 400. |

Cada persona hace también la parte del **cliente** de sus milestones (imprimir la salida con el formato del enunciado).

## Acuerdos comunes (antes de empezar)

M5, M6 y M7 van encadenados, así que estas piezas tienen que estar acordadas:

1. **`parse_query(text)`** (lo hace A, lo primero)
   Recibe la ruta y devuelve un diccionario de listas:
   ```python
   parse_query("/users_M5?countries=FR,GB&age=30,31")
   # -> {"countries": ["FR", "GB"], "age": ["30", "31"]}
   ```
   La usan M3, M5, M6 y M7.

2. **`filter_users(params)`** (lo hace C)
   El filtro de M5 va en una función aparte que recibe el diccionario de `parse_query`. M6 la llama cuando no hay errores.

3. **M6 ignora `user_ID` y `access_token`** (lo tiene en cuenta D)
   M7 le pasa la URL con esos campos; no deben salir como *Field Error*.

4. **Los datos se cargan una sola vez**
   `json_rand_users_5000.json` se lee al principio de `server.ipynb`, fuera de las funciones.

## Notas sobre los datos

- **País** → campo `nat` (AU, BR, CA, CH, DE, DK, ES, FI, FR, GB, IE, IR, NO, NL, NZ, TR, US).
- **Edad** → `dob.age`.
- **Mes** → mes de **nacimiento** (`dob.date`, caracteres 5–7), **no** el de registro. Comprobado: con `dob` la consulta del ejemplo de M5 da **165** usuarios y el primero es *Linne Hoogkamer*, igual que en el enunciado (con `registered` saldrían 175).
- **CSV de M7** (`file_access_token_M7.csv`): separador `;`, columnas `User_ID;Access_Token`. Comparad el `user_ID` en el mismo tipo (los dos como texto o los dos como número).
- En el enunciado de M7 aparece `user_ID` y también `userID`; usamos **`user_ID`**, que es el del endpoint y de los mensajes de error.

## Cómo probar

1. Ejecutar la celda de `server.ipynb` (se queda corriendo en `http://localhost:8080`).
2. En `client.ipynb`, descomentar el endpoint y ejecutar.
3. **Después de cambiar el servidor**: *Interrupt* → volver a ejecutar la celda. Si aparece un error de puerto en uso (`WinError 10048`), usar *Restart*.
