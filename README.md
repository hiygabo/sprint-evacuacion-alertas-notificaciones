# SismoPaz — Sistema de Evacuaciones y Alertas Sísmicas

Aplicación web para la gestión de alertas sísmicas, puntos de evacuación y directorio de emergencias de la ciudad de La Paz.

El sistema está formado por:

- **Backend:** API REST desarrollada con NestJS, TypeORM y PostgreSQL + PostGIS.
- **Frontend:** aplicación web desarrollada con React, Vite y Tailwind CSS.
- **Base de datos:** PostgreSQL con la extensión espacial PostGIS.
- **Datos de prueba:** archivo `script.sql` ubicado en la raíz del proyecto.

---

## 1. Tecnologías y librerías utilizadas

No es necesario instalar estas librerías una por una: todas están declaradas en los archivos `package.json` y se instalan automáticamente con `npm install`.

### Backend (`sprint-evacuaciones-alertas`)

| Librería | Para qué se usa |
|---|---|
| `@nestjs/common`, `@nestjs/core`, `@nestjs/platform-express` | Framework del backend y servidor HTTP |
| `@nestjs/config` | Lectura de variables de entorno desde `.env` |
| `@nestjs/typeorm` + `typeorm` | Conexión y mapeo de la base de datos |
| `pg` | Driver de PostgreSQL |
| `reflect-metadata` + `rxjs` | Dependencias internas de NestJS |
| `typescript`, `ts-node`, `ts-loader` | Compilación y ejecución de TypeScript |
| `jest`, `supertest` | Pruebas automatizadas |
| `oxlint`, `prettier` | Revisión de código y formato |

### Frontend (`sprint-evacuaciones-alertas-front-react/frontend-alertas`)

| Librería | Para qué se usa |
|---|---|
| `react` + `react-dom` | Interfaz de usuario |
| `vite` + `@vitejs/plugin-react` | Servidor de desarrollo y compilación |
| `typescript` | Tipado del código |
| `axios` | Comunicación con la API del backend |
| `tailwindcss` + `@tailwindcss/vite` | Estilos de la interfaz |
| `leaflet` + `react-leaflet` | Mapas interactivos y puntos de evacuación |
| `lucide-react` | Iconos de la interfaz |
| `eslint` | Revisión del código |

---

## 2. Requisitos previos

Antes de ejecutar el sistema se debe tener instalado:

1. **Node.js 20.19 o superior** (se recomienda Node.js 22 LTS o 24 LTS).
2. **npm** (se instala junto con Node.js).
3. **PostgreSQL 14 o superior**.
4. **PostGIS 3 o superior** (extensión espacial de PostgreSQL).
5. Un navegador actualizado (Chrome, Edge o Firefox).
6. Conexión a internet para que el mapa cargue las imágenes de OpenStreetMap.

Para comprobar las versiones instaladas:

```bash
node -v
npm -v
psql --version
```

> Si `psql` no se reconoce como comando, se puede usar la ruta completa, por ejemplo:
> `"C:\Program Files\PostgreSQL\16\bin\psql.exe"`, o utilizar pgAdmin.

---

## 3. Estructura del proyecto

```text
SISTEMA_TERREMOTOS/
├── README.md
├── script.sql                              # Datos de prueba
├── sprint-evacuaciones-alertas/            # Backend NestJS
│   ├── src/
│   ├── .env.example
│   └── package.json
└── sprint-evacuaciones-alertas-front-react/
    ├── package.json                        # Dependencias complementarias del frontend
    └── frontend-alertas/                   # Aplicación React + Vite
        ├── src/
        └── package.json
```

> **Importante:** el frontend tiene dependencias repartidas en dos `package.json`: uno en `sprint-evacuaciones-alertas-front-react` y otro en `frontend-alertas`. Por eso los pasos indican ejecutar `npm install` en ambas carpetas.

---

## 4. Preparar la base de datos

### 4.1. Crear la base de datos

Abrir una terminal y entrar a PostgreSQL como usuario administrador:

```bash
psql -U postgres
```

Dentro de `psql`, ejecutar:

```sql
CREATE DATABASE sistema_terremotos;
\c sistema_terremotos
CREATE EXTENSION IF NOT EXISTS postgis;
\q
```

También se puede hacer desde **pgAdmin**:

1. Crear una base de datos llamada `sistema_terremotos`.
2. Abrir el **Query Tool** sobre esa base de datos.
3. Ejecutar `CREATE EXTENSION IF NOT EXISTS postgis;`.

### 4.2. Verificar PostGIS

```bash
psql -U postgres -d sistema_terremotos -c "SELECT PostGIS_Version();"
```

Si el comando devuelve una versión, PostGIS está correctamente instalado.

> Si aparece un error indicando que no existe `postgis.control`, se debe instalar PostGIS desde el instalador de PostgreSQL (Stack Builder) o desde el gestor de paquetes del sistema operativo.

---

## 5. Configurar el backend

Entrar a la carpeta del backend:

```bash
cd D:\SISTEMA_TERREMOTOS\sprint-evacuaciones-alertas
```

Crear el archivo `.env` a partir del ejemplo.

**Windows PowerShell:**

```powershell
Copy-Item .env.example .env
```

**Linux / macOS:**

```bash
cp .env.example .env
```

Abrir `.env` y ajustar los datos de conexión:

```env
DB_HOST=localhost
DB_PORT=5432
DB_USERNAME=postgres
DB_PASSWORD=TU_CONTRASEÑA_DE_POSTGRES
DB_NAME=sistema_terremotos
PORT=3000
```

> No se debe subir el archivo `.env` con contraseñas al repositorio.

---

## 6. Instalar las dependencias

### 6.1. Backend

```bash
cd D:\SISTEMA_TERREMOTOS\sprint-evacuaciones-alertas
npm install
```

### 6.2. Frontend

```bash
cd D:\SISTEMA_TERREMOTOS\sprint-evacuaciones-alertas-front-react
npm install

cd frontend-alertas
npm install
```

El primer `npm install` instala Axios, Tailwind CSS, Leaflet y los iconos. El segundo instala React, Vite y las herramientas de desarrollo del frontend.

---

## 7. Crear las tablas y cargar los datos de prueba

El backend tiene `synchronize: true`, por lo que **crea las tablas automáticamente al iniciarse** si la base de datos existe y PostGIS está habilitado.

### Paso 1: iniciar el backend

En una terminal:

```bash
cd D:\SISTEMA_TERREMOTOS\sprint-evacuaciones-alertas
npm run start:dev
```

Esperar hasta ver un mensaje similar a:

```text
Nest application successfully started
```

Dejar esa terminal abierta.

### Paso 2: ejecutar el script de datos de prueba

Abrir una segunda terminal y ejecutar desde la raíz del proyecto:

```bash
cd D:\SISTEMA_TERREMOTOS
psql -U postgres -d sistema_terremotos -f script.sql
```

Esto carga:

- Los 9 macrodistritos de La Paz.
- Usuarios de prueba con diferentes roles.
- Directorio de emergencias.
- Puntos de evacuación con coordenadas.
- Alertas sísmicas de ejemplo.
- Notificaciones y zonas registradas.

> **Advertencia:** `script.sql` primero vacía las tablas y luego inserta los datos. No se debe ejecutar si ya se ingresaron datos reales que se quieran conservar.
>
> Si el script falla porque las tablas no existen, primero se debe iniciar el backend y esperar a que TypeORM las cree; después volver a ejecutar el script.

---

## 8. Ejecutar el frontend

En una tercera terminal:

```bash
cd D:\SISTEMA_TERREMOTOS\sprint-evacuaciones-alertas-front-react\frontend-alertas
npm run dev
```

Vite mostrará una dirección similar a:

```text
Local: http://localhost:5173/
```

Abrir esa dirección en el navegador. El backend debe seguir ejecutándose en `http://localhost:3000`.

> Si el puerto `5173` está ocupado, Vite puede usar otro (por ejemplo, `5174`). Usar la dirección que muestre la terminal.

---

## 9. Usuarios de prueba

Todos los usuarios de ejemplo tienen la contraseña **`123456`**.

| Rol | Correo | Contraseña |
|---|---|---|
| Administrador | `admin@sismopaz.bo` | `123456` |
| Sismólogo | `sismologo@sismopaz.bo` | `123456` |
| Ciudadano | `ciudadano@sismopaz.bo` | `123456` |
| Ciudadano | `maria@sismopaz.bo` | `123456` |
| Ciudadano | `luis@sismopaz.bo` | `123456` |
| Sismólogo | `roberto@sismopaz.bo` | `123456` |

También se puede crear una cuenta nueva desde el botón **Registrarme**; las cuentas creadas desde la interfaz obtienen el rol **CIUDADANO**.

### Funciones principales por rol

- **Ciudadano:** consulta alertas, registra sus zonas y revisa notificaciones.
- **Sismólogo:** emite y cierra alertas sísmicas y selecciona los macrodistritos afectados.
- **Administrador:** gestiona puntos de evacuación y el directorio de emergencias.

---

## 10. Resumen de ejecución rápida

Con la base de datos ya creada, para levantar el sistema se necesitan dos terminales:

```bash
# Terminal 1 — Backend
cd D:\SISTEMA_TERREMOTOS\sprint-evacuaciones-alertas
npm run start:dev
```

```bash
# Terminal 2 — Frontend
cd D:\SISTEMA_TERREMOTOS\sprint-evacuaciones-alertas-front-react\frontend-alertas
npm run dev
```

Luego abrir en el navegador:

```text
http://localhost:5173
```

La carga de datos con `psql -U postgres -d sistema_terremotos -f script.sql` solo se necesita la primera vez o cuando se quieran restaurar los datos de prueba.

---

## 11. Direcciones y puertos

| Servicio | Dirección |
|---|---|
| Backend | `http://localhost:3000` |
| Frontend | `http://localhost:5173` |
| Base de datos | `localhost:5432` |

La URL del backend está configurada en:

```text
sprint-evacuaciones-alertas-front-react/frontend-alertas/src/services/api.ts
```

Si se cambia el puerto del backend en el archivo `.env`, también se debe actualizar `baseURL` en ese archivo.

Para comprobar que el backend responde, se puede abrir en el navegador:

```text
http://localhost:3000/alertas
http://localhost:3000/macrodistritos
```

---

## 12. Comandos útiles

### Backend

```bash
npm run start:dev     # Desarrollo con recarga automática
npm run start         # Ejecución normal
npm run build         # Compilar para producción
npm run start:prod    # Ejecutar la versión compilada
npm run test          # Pruebas unitarias
npm run test:e2e      # Pruebas de integración
npm run lint          # Revisar el código
```

### Frontend

```bash
npm run dev           # Servidor de desarrollo
npm run build         # Compilar para producción
npm run preview       # Previsualizar la compilación
npm run lint          # Revisar el código
```

---

## 13. Solución de problemas frecuentes

### Error: `ECONNREFUSED 127.0.0.1:5432`

PostgreSQL no está iniciado o el puerto no es correcto.

- Verificar que el servicio de PostgreSQL esté en ejecución.
- Revisar `DB_HOST` y `DB_PORT` en el archivo `.env`.

### Error: `password authentication failed for user "postgres"`

La contraseña de `DB_PASSWORD` no coincide con la de PostgreSQL. Actualizarla en `.env`.

### Error: `database "sistema_terremotos" does not exist`

Crear la base de datos con los comandos de la sección 4.

### Error: `type "geometry" does not exist` o error relacionado con PostGIS

La extensión PostGIS no está habilitada. Ejecutar:

```sql
CREATE EXTENSION IF NOT EXISTS postgis;
```

### Error: `relation "usuarios" does not exist` al ejecutar `script.sql`

Las tablas todavía no fueron creadas. Iniciar primero el backend (`npm run start:dev`), esperar a que NestJS termine de iniciar y volver a ejecutar el script.

### El frontend carga, pero no muestra datos

- Confirmar que el backend esté ejecutándose en `http://localhost:3000`.
- Revisar la consola del navegador y la terminal del backend.
- Verificar que los datos de prueba se hayan cargado con `script.sql`.

### El mapa no muestra las imágenes

Leaflet carga las imágenes desde OpenStreetMap y los marcadores desde `unpkg.com`. Es necesario tener conexión a internet.

### Error: `Cannot find module 'axios'`, `lucide-react` o `tailwindcss`

El frontend tiene dependencias en dos carpetas. Ejecutar `npm install` primero en `sprint-evacuaciones-alertas-front-react` y después en `sprint-evacuaciones-alertas-front-react/frontend-alertas`.

### Los acentos se ven incorrectos al ejecutar `script.sql`

En Windows, configurar la consola en UTF-8 antes de ejecutar el script:

```powershell
chcp 65001
```

### El puerto 3000 está ocupado

Cambiar `PORT` en `.env` y actualizar `baseURL` en `frontend-alertas/src/services/api.ts`.

### `npm install` falla

- Verificar que la versión de Node.js sea 20.19 o superior.
- Eliminar `node_modules` y `package-lock.json` y volver a ejecutar `npm install`.
- En Windows, ejecutar la terminal como administrador si hay problemas de permisos.

---

## 14. Notas para la evaluación

- Las contraseñas se almacenan en texto plano y el inicio de sesión es básico: es una versión académica/demostrativa, no apta para producción.
- `synchronize: true` está pensado para desarrollo; en producción se deben usar migraciones y desactivar esa opción.
- La aplicación no usa autenticación con tokens; el usuario se guarda en `localStorage` del navegador.
- El mapa requiere conexión a internet.
- Los datos iniciales se pueden restaurar en cualquier momento ejecutando nuevamente `script.sql`.
