# ▶️ Cómo correr el proyecto

## Lo que necesitas instalado
- **Node.js** 20 o superior
- **Angular CLI 21**: `npm install -g @angular/cli`
- **Java 17** y **PostgreSQL** (para el backend)
- **VS Code** (frontend) e **IntelliJ** (backend)

## 1. Levanta el backend
1. Clona el backend: `git clone https://github.com/Dayanna14/EcoRecicla_Backend.git`
2. Revisa en `application.properties` que el nombre de la base, el usuario y la contraseña de PostgreSQL sean los de tu computadora.
3. Córrelo desde IntelliJ (botón ▶ en la clase principal).
4. Debe quedar en **http://localhost:8080**. Para probar, abre http://localhost:8080/api/centrosacopio en el navegador: tiene que salir un JSON.

> El backend ya tiene `CorsConfig` para aceptar peticiones de `http://localhost:4200` (está en la rama `dayana` del backend).

## 2. Levanta el frontend
En la terminal de VS Code (Command Prompt):
```
git clone https://github.com/Dayanna14/EcoRecicla_Frontend.git
cd EcoRecicla_Frontend
git checkout tu-rama
npm install
ng serve
```
Abre **http://localhost:4200**.

## Librerías que usa el proyecto
| Librería | Para qué |
|---|---|
| `@angular/material` | Componentes (tablas, formularios, diálogos, notificaciones) |
| `leaflet` + `@bluehalo/ngx-leaflet` | Mapa de centros de acopio |
| `@swimlane/ngx-charts` | Gráficos de reportes y rankings |
| `@tensorflow/tfjs` | Clasificador de materiales con IA |

Si falta alguna, `npm install` las instala todas desde `package.json`.

## Problemas comunes
| Error | Solución |
|---|---|
| La tabla sale vacía y en consola dice `status: 0` | El backend no está corriendo, o no está en el puerto 8080 |
| `CORS policy` en la consola | Usa la rama del backend que tiene `CorsConfig` |
| `modelo/metadata.json 404` | Falta el modelo de IA en `public/modelo/` (HUF40) |
| La pantalla no se actualiza después de cargar datos | Falta `this.cdr.detectChanges()` — ver [[Reglas del código]] |
| `ng` no se reconoce como comando | Instala Angular CLI: `npm install -g @angular/cli` |
