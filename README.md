# Inicio de sesión por voz (Voice Authentication System)

Autenticación de usuarios mediante frase de seguridad y verificación de similitud de voz. Frontend en HTML/JS/CSS y backend en Node.js/Express con análisis de audio (MFCC y descriptores espectrales).

## Características
- Registro con usuario, frase de voz y muestra de audio
- Inicio de sesión validando frase y similitud de voz
- Umbrales de similitud configurados (aceptación típica ≥85% en servidor)
- Almacenamiento de muestras en `uploads/voice_samples/`
- API REST con `multipart/form-data`

## Requisitos
- Node.js 18+
- MySQL 8+ (o compatible)
- Micrófono y navegador con permisos (Chrome recomendado)

## Instalación
1) Instalar dependencias
```
npm install
```

2) Variables de entorno `.env`
```
PORT=3000
DB_HOST=localhost
DB_USER=tu_usuario
DB_PASSWORD=tu_password
DB_NAME=voice_auth_db
JWT_SECRET=un_secreto_seguro
```

3) Base de datos
Ejecuta el script SQL:
```
mysql -u tu_usuario -p < database.sql
```
Esto crea la base `voice_auth_db` y las tablas `users` y `sessions`.

## Ejecutar
- Desarrollo (con nodemon):
```
npm run dev
```
- Producción:
```
npm start
```
Luego abrir: `http://localhost:3000`

## Uso
1) Registro:
- Ir a “Regístrate”, ingresar usuario
- Pulsar “Grabar Frase Secreta”, hablar una frase clara
- Pulsar “Registrarse” (envía `username`, `voicePassphrase`, `voiceFile`)

2) Inicio de Sesión:
- Ir a “Iniciar Sesión”, escribir usuario
- Pulsar “Hablar Frase Secreta”, repetir la misma frase
- Pulsar “Iniciar Sesión” (si similitud ≥ umbral, retorna JWT y pantalla de bienvenida)

## Endpoints
- POST `/api/register` (multipart/form-data)
  - Campos: `username` (string), `voicePassphrase` (string), `voiceFile` (file WAV/WebM)
  - Respuesta 200: `{ message }`

- POST `/api/login` (multipart/form-data)
  - Campos: `username`, `voicePassphrase`, `voiceFile`
  - Respuesta 200: `{ token, similarity, message }`
  - Errores 401 con detalle y `similarity` si está por debajo del umbral

## Estructura del proyecto
```
public/
  index.html
  app.js
  styles.css
server.js
uploads/
  voice_samples/
package.json
database.sql
```

## Notas
- El cliente graba en WebM y lo convierte a WAV antes de enviar.
- La similitud se calcula con MFCC, RMS y otros descriptores en `server.js`.
- Los archivos en `uploads/` y `node_modules/` no deben versionarse.

## Licencia
MIT
