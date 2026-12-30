# Evidencias · Laboratorio Person API (Keycloak)

- **Alumno:** Anderson Fuentes
- **Repositorio (main):** https://github.com/andersonfuentesp/claude-ai-spring-boot-plantilla
- **Base:** rama `feature/person-api-jwt-keycloak-loki` (v1.0.2), llevada a `main`
- **Entorno:** WSL (Ubuntu) en la laptop corporativa, con Docker Engine, Docker Compose v2 y Skaffold v2; Maven 3.9 con Java 25 corre dentro de Docker
- **Zscaler:** la red corporativa inspecciona TLS, así que Maven usa una imagen local `maven:3.9-eclipse-temurin-25` con el certificado raíz de Zscaler importado. El repositorio no se modificó
- **Marcación del laboratorio:** `laboratorio-person-api.html`, en esta misma carpeta

## Evidencias que pide el cierre

- [x] `docker compose ps` con los cuatro servicios Up → Misión 2 (`02b-stack-up.png`)
- [x] Carga decodificada del JWT y entrada del JWKS con su `kid`, sin el token completo → Misión 3 (`03-jwt.png`)
- [x] Respuestas del refresh, del refresh tras el logout y de la API tras el logout → Misión 7 (`07-refresh-logout.png`)
- [x] Tabla de códigos con un comando por código → Misión 5
- [x] Dashboard filtrado por WARN y consulta de rechazos por status → Misión 6 (`06a-dashboard-warn.png` y `06b-loki-status.png`)
- [x] Fallo del test sin `audiences`, con la explicación → Misión 10 (`10b-test-audiences.png`)

---

## Misión 1 · Preparar el entorno

- [x] Docker y Compose responden con su versión (Docker Engine en WSL)
- [x] `skaffold version` dice v2.x
- [x] Los puertos 8080, 8081, 3000 y 3100 están libres
- [x] La rama activa es `feature/person-api-jwt-keycloak-loki`

![01-preparar](evidencias/01-preparar.png)

**`skaffold version` responde v0.25 y el build falla con «unknown api version». Qué pasa?**  
Es el paquete snap «skaffold», que no es el oficial y trae una versión de 2019. Hay que quitarlo, instalar el binario oficial v2 y ejecutar `hash -r` para que la terminal olvide la ruta antigua.

---

## Misión 2 · Levantar el stack con Skaffold

- [x] Skaffold termina con «Build [claude-ai-spring-boot-plantilla] succeeded»
- [x] Los cuatro contenedores aparecen como `Up` y la app usa la imagen `:<commit>`
- [x] El health check devuelve `"status":"UP"`
- [x] Se ven el login de Grafana y la página de Keycloak

![02a-skaffold-build](evidencias/02a-skaffold-build.png)

![02b-stack-up](evidencias/02b-stack-up.png)

![02c-grafana](evidencias/02c-grafana.png)

![02d-keycloak](evidencias/02d-keycloak.png)

**Por qué `--cache-artifacts=false`?**  
Skaffold no tiene deployer de Compose: el despliegue es un hook que corre después del build. Si la imagen ya está en la caché de Skaffold, el build se salta y el hook con él, y no se levantaría nada.

**`docker compose ps` dice «Up» pero el primer token falla. Por qué?**  
Los servicios no tienen healthcheck: «Up» solo significa que el proceso arrancó. Keycloak todavía está importando el realm; por eso se espera al `.well-known`.

---

## Misión 3 · Conseguir y leer un JWT de Keycloak

- [x] La respuesta trae `expires_in: 300` y `refresh_expires_in: 0`
- [x] La cabecera es `RS256` con un `kid` que aparece en el JWKS con `use: sig`
- [x] La carga tiene `iss` http://localhost:8081/realms/persons, `aud` persons-api, `azp` persons-writer y `scope` con persons.read y persons.write
- [x] `exp − iat` da 300

![03-jwt](evidencias/03-jwt.png)

**Si cualquiera puede leer la carga, qué impide que alguien cambie el scope?**  
La firma RS256. Keycloak la calcula con su clave privada, que nunca sale de Keycloak, y la API la comprueba con la clave pública del JWKS. Si cambia un solo carácter, la firma no cuadra y la API responde 401. Y como la API solo tiene la clave pública, tampoco puede fabricar tokens.

**Por qué no hay refresh token?**  
Porque `client_credentials` es comunicación entre máquinas: el cliente tiene su secreto y pide otro token cuando caduca. El refresh token solo aparece cuando inicia sesión un usuario (misión 7).

---

## Misión 4 · CRUD con bloqueo optimista

- [x] Las dos creaciones devuelven 201, `Location: /api/v1/persons/1` en la primera, y `version: 0`
- [x] La página 1 contiene a Alan y `totalElements` es 2
- [x] El primer PUT deja `version: 1`; el segundo devuelve 409
- [x] DELETE devuelve 204 y la lectura posterior, 404

![04-crud](evidencias/04-crud.png)

**Qué problema real evita el 409 del segundo PUT?**  
La actualización perdida. Si dos clientes leen la versión 0 y el primero guarda, el segundo sobrescribiría esos cambios sin saberlo. Con `@Version`, el segundo recibe 409 y tiene que volver a leer.

---

## Misión 5 · Provocar cada error

- [x] 401 sin token, 404 con id 999, 409 «Email is already in use» y 201 con el email en mayúsculas
- [x] 400 con `errors` para `firstName` y `email`, y 400 «Unknown sort property: noExiste»
- [x] Con el token de solo lectura: GET 200 y POST 403 con `error="insufficient_scope"`
- [x] Keycloak: secreto malo → 401 `unauthorized_client`; contraseña con persons-writer → 400 «Client not allowed for direct access grants»

![05a-errores-api](evidencias/05a-errores-api.png)

![05b-scope-keycloak](evidencias/05b-scope-keycloak.png)

| Código | Comando | Por qué |
|---|---|---|
| 401 | `curl -s -o /dev/null -w '%{http_code}\n' localhost:8080/api/v1/persons` | Petición sin token |
| 404 | `curl -s -o /dev/null -w '%{http_code}\n' -H "$H" localhost:8080/api/v1/persons/999` | La persona no existe |
| 409 | `curl -s -H "$H" -H "$J" localhost:8080/api/v1/persons -d '{"firstName":"A","lastName":"B","email":"ada@example.com"}'` | Email ya en uso (restricción única `uk_person_email`) |
| 201 | `curl -s -o /dev/null -w '%{http_code}\n' -H "$H" -H "$J" localhost:8080/api/v1/persons -d '{"firstName":"A","lastName":"B","email":"ADA@EXAMPLE.COM"}'` | No choca: H2 distingue mayúsculas y el servicio no normaliza |
| 400 | `curl -s -H "$H" -H "$J" localhost:8080/api/v1/persons -d '{"firstName":"","lastName":"X","email":"no-es-email"}'` | Validación: `errors` nombra `firstName` y `email` |
| 400 | `curl -s -H "$H" 'localhost:8080/api/v1/persons?sort=noExiste'` | Unknown sort property: noExiste |
| 403 | `curl -s -D - -o /dev/null -H "Authorization: Bearer $RO" -H "$J" localhost:8080/api/v1/persons -d '{"firstName":"C","lastName":"D","email":"c@example.com"}'` | Token de `persons-reader`: `insufficient_scope` |
| 401 (Keycloak) | `curl -s -w ' %{http_code}\n' $KC/token -d grant_type=client_credentials -d client_id=persons-writer -d client_secret=incorrecta` | Secreto de cliente incorrecto: `unauthorized_client` |
| 400 (Keycloak) | `curl -s -w ' %{http_code}\n' $KC/token -d grant_type=password -d client_id=persons-writer -d client_secret=persons-writer-secret -d username=demo -d password=demo-password` | El cliente no admite login con contraseña |

`$H` es la cabecera con el token de `persons-writer`, `$J` el `Content-Type`, `$RO` un token de `persons-reader` y `$KC` la ruta `localhost:8081/realms/persons/protocol/openid-connect`.

**Por qué `ADA@EXAMPLE.COM` no choca con `ada@example.com`?**  
El 409 lo da la restricción única `uk_person_email` de la tabla, y en H2 esa comparación distingue mayúsculas. El servicio no normaliza los emails, así que la misma dirección puede registrarse dos veces. Para evitarlo habría que guardarlos en minúsculas antes de insertar.

**Qué diferencia hay entre 401 y 403?**  
401: la API no sabe quién eres (sin token, token caducado o firma inválida). 403: sabe quién eres, pero tu token no tiene el scope que pide el método (`persons.write`).

---

## Misión 6 · Grafana y Loki

- [x] El dashboard muestra eventos INFO y WARN
- [x] Con level = WARN se ven líneas «Access rejected» (401 y 403) y «Request rejected» (400, 404 y 409)
- [x] La consulta por `status` cuadra con los errores provocados en las misiones 4 y 5
- [x] Aparece «Request rejected status=404 uri=/api/v1/persons/999»

![06a-dashboard-warn](evidencias/06a-dashboard-warn.png)

![06b-loki-status](evidencias/06b-loki-status.png)

![06c-404-999](evidencias/06c-404-999.png)

**Cuántos rechazos cuenta Loki frente a los provocados, y aparecen los de Keycloak?**  
En las misiones 4 y 5 se provocaron 400 → 2, 401 → 1, 403 → 1, 404 → 2 y 409 → 2, y Loki cuenta lo mismo (captura `06b`). Los rechazos de Keycloak no aparecen. En el regexp se usaron comillas invertidas: con comillas dobles, LogQL pide escribir `\\d`.

**Por qué no aparecen en Loki el secreto malo ni el 400 de Keycloak?**  
Porque esos rechazos ocurren en Keycloak, que no envía sus logs a Loki; se ven con `docker compose logs keycloak`. La app solo registra lo que le llega a ella: los 401 y 403 de `SecurityConfig` («Access rejected») y los 400, 404 y 409 de `ApiExceptionHandler` («Request rejected»).

**Por qué los logs llevan solo dos etiquetas?**  
Loki indexa solo las etiquetas (`app` y `level`). Una etiqueta con muchos valores distintos, como el id de persona o el código HTTP, haría crecer el índice sin control; el texto se filtra y se extrae en la consulta con `|=` y `regexp`.

---

## Misión 7 · Refresh token y logout

- [x] El login trae `expires_in: 300` y `refresh_expires_in: 1800`
- [x] El refresh devuelve access y refresh nuevos, y la API responde 200 con el access renovado
- [x] El refresh antiguo `RT1` todavía da 200
- [x] Tras el logout (204), el refresh da 400 «Session not active», pero el access sigue dando 200

![07-refresh-logout](evidencias/07-refresh-logout.png)

**Por qué el access sigue valiendo después del logout?**  
La API no le pregunta a Keycloak en cada petición: verifica la firma con la clave pública en caché. El logout borra la sesión en Keycloak, así que el refresh muere al instante, pero el access vive hasta su `exp`. Por eso dura solo 300 segundos.

**Por qué `RT1` sigue sirviendo, y cómo se evitaría?**  
Por defecto Keycloak entrega un refresh nuevo en cada renovación, pero no invalida el anterior mientras la sesión siga viva. Activando *Revoke Refresh Token* con *Max reuse 0* (Realm settings › Tokens), reutilizar `RT1` daría 400.

---

## Misión 8 · Qué datos se pierden y cuáles se quedan

- [x] `docker volume ls` no lista ningún volumen del proyecto
- [x] Tras stop/start: 0 personas, pero el token sigue dando 200 y el refresh también
- [x] Tras stop/start, los logs anteriores siguen en Loki
- [x] Tras down y build: 0 logs, token 401 y refresh 400

![08a-stop-start](evidencias/08a-stop-start.png)

![08b-loki-tras-stop](evidencias/08b-loki-tras-stop.png)

![08c-down-build](evidencias/08c-down-build.png)

![08d-loki-vacio](evidencias/08d-loki-vacio.png)

**Por qué las personas se pierden incluso con stop/start?**  
La base es H2 en memoria: vive en el proceso Java, no en el disco del contenedor. Al parar la app desaparece, y Flyway vuelve a crear la tabla vacía al arrancar. Loki y Keycloak, en cambio, escriben en el disco del contenedor, que sobrevive a stop/start pero no a `down`.

**Qué se añadiría para que los logs sobrevivan a un `down`, y qué riesgo trae?**  
Un volumen para `/loki` en el servicio de Loki (y otro para `/var/lib/grafana`). El riesgo: sin retención configurada, el volumen crece sin límite, y Grafana pasaría a ignorar `GF_SECURITY_ADMIN_PASSWORD`, que solo se aplica al crear su base por primera vez.

---

## Misión 9 · Desplegar un cambio con Skaffold

- [x] Skaffold etiqueta la imagen como `claude-ai-spring-boot-plantilla:lab1` y la app la usa
- [x] Loki muestra «Person created id=1 (lab)»
- [x] El token de antes del build ya no sirve: Keycloak también se recreó (ver la nota)
- [x] `git status` vuelve a estar limpio

![09a-skaffold-lab1](evidencias/09a-skaffold-lab1.png)

![09b-token-tras-recrear](evidencias/09b-token-tras-recrear.png)

![09c-loki-lab](evidencias/09c-loki-lab.png)

![09d-git-limpio](evidencias/09d-git-limpio.png)

**Nota sobre el entorno.** El lab se ensayó con podman-compose, que recrea los cuatro contenedores cuando cambia uno. Este lab se desarrolló en WSL con Docker Compose, que solo recrea el servicio que cambió: después de `skaffold build -t lab1`, Keycloak siguió arriba y el token de antes todavía dio 200 (captura `09a`). Para comprobar el criterio se reprodujo lo que hace podman-compose con `docker compose up -d --force-recreate --no-build`: Keycloak arrancó con claves nuevas y el token de antes dio 401 con «no matching key(s) found» (captura `09b`).

**Por qué `-t lab1` y no la etiqueta por defecto?**  
Skaffold etiqueta con el commit, y si hay cambios sin commitear añade `-dirty`. Un segundo cambio produce la misma etiqueta `<commit>-dirty`; en el ensayo con podman-compose, Compose ve la misma imagen, no recrea la app y sigue corriendo el código viejo. Una etiqueta nueva obliga a recrear y deja claro en `docker compose ps` qué versión corre.

**Por qué se recrean los cuatro contenedores y no solo la app?**  
Con Podman, podman-compose recrea todo el proyecto cuando cambia un servicio, porque la app depende de Keycloak y Loki. Keycloak arranca con claves de firma nuevas y sin sesiones, así que todos los tokens y refresh anteriores dejan de valer. Con Docker Compose solo se recrea la app, como se ve en la captura `09a`.

---

## Misión 10 · Romper un test a propósito y leer la CI

- [x] `mvn -B verify` termina con 9 tests (7 de PersonApiTest y 2 de H2ConsoleTest) y 0 fallos
- [x] El test falla con «Status expected:<401 UNAUTHORIZED> but was:<200 OK>»
- [x] Tras restaurar, `git status` está limpio

![10a-tests-verde](evidencias/10a-tests-verde.png)

![10b-test-audiences](evidencias/10b-test-audiences.png)

**Explicación del fallo.** Al quitar `audiences: persons-api` de `application.yml`, la API deja de exigir que el token sea para ella. El test `rejectsMissingOrInvalidToken` lo detecta en el quinto caso de su bucle: un token con `aud: other-api` que debería dar 401 y ahora da 200. Los dos comandos de Maven corrieron dentro de Docker, con la imagen `maven:3.9-eclipse-temurin-25` (Java 25) y el proyecto montado como volumen.

| Si pasa esto | Lo detecta |
|---|---|
| Un test roto | `verify`: `mvn -B verify` y los informes de Surefire |
| Un error de sintaxis en `docker-compose.yml` | `image`: `docker compose config --quiet` |
| El Dockerfile ya no construye | `image`: `docker compose build app`, que solo corre si `verify` pasó |

**Qué token del test pasa a ser aceptado?**  
El que lleva `aud: other-api`. Sin `audiences`, la API acepta cualquier token bien firmado por el emisor, aunque Keycloak lo haya emitido para otra aplicación.

---

## Reto · Simulacro de incidentes con Keycloak

- [x] A: pedir token falla (`000`, curl exit 7), pero la API sigue aceptando el token que ya tenía: 200
- [x] B: el token anterior da 401 con «no matching key(s) found»
- [x] B: el refresh anterior da 400 «Invalid refresh token»
- [x] Con tokens nuevos, la API vuelve a responder 200

![reto-a](evidencias/reto-a.png)

![reto-b](evidencias/reto-b.png)

![reto-ok](evidencias/reto-ok.png)

**En A, por qué la API sigue funcionando sin Keycloak?**  
Porque ya había descargado el JWKS y lo tiene en caché: verificar no requiere hablar con Keycloak. Lo que se cae es la emisión de tokens nuevos, y cuando caduquen los actuales (300 s), los clientes se quedan fuera.

**En B, por qué ni el access ni el refresh sobreviven?**  
Keycloak corre con `start-dev` y su base vive dentro del contenedor. Al recrearlo genera claves de firma nuevas (el `kid` antiguo ya no está en el JWKS) y pierde todas las sesiones. En producción, Keycloak usa una base externa y conserva claves y sesiones.

---

## Limpieza

- [x] `docker compose down` y `docker rmi claude-ai-spring-boot-plantilla:lab1`
- [x] `docker volume rm m2` (caché de Maven de la misión 10)
