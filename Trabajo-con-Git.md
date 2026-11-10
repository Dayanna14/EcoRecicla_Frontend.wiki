# 🌿 Trabajo con Git

## Ramas
| Rama | Para qué |
|---|---|
| `main` | Versión estable que se entrega. **Nadie programa directo aquí.** |
| `dayana` | Rama de integración: aquí se van uniendo los avances de todos |
| `nayara` · `axel` · `jhon` · `franco` | Cada uno trabaja **solo en su rama** |

```
tu rama ──► dayana (se une y se prueba) ──► main (cuando todo funciona)
```

## Día a día
**Antes de empezar**, trae lo último que subieron los demás:
```
git checkout tu-rama
git pull origin dayana
```

**Cuando terminas algo**, guárdalo y súbelo:
```
git add .
git commit -m "HUF27: registrar entrega con combos reales"
git push origin tu-rama
```
💡 Empieza el mensaje del commit con el código de la HU (`HUF27:`). Así se sabe qué historia avanzaste.

## Si sale un conflicto
Pasa cuando dos personas cambian la misma parte de un archivo, casi siempre `app.routes.ts` o `menucomponent.html`.
1. VS Code marca el conflicto con `<<<<<<<`, `=======` y `>>>>>>>`.
2. Normalmente hay que **quedarse con las dos partes** (tus rutas y las del otro). Haz clic en **"Accept Both Changes"**.
3. Revisa que no queden comas faltantes ni líneas repetidas.
4. Guarda, y luego:
```
git add .
git commit
git push origin tu-rama
```
Para evitarlos, escribe **solo dentro de tu bloque comentado** en esos archivos.

## Archivos que no se suben
- `node_modules/` (se instala con `npm install`)
- `dist/` (se genera al compilar)
- Contraseñas o tokens: **nunca** van en el código ni en GitHub

## Avisos entre el equipo
Usamos los [issues](https://github.com/Dayanna14/EcoRecicla_Frontend/issues) para pedir correcciones. Si te mencionan (`@tu-usuario`), te llega un correo. Cuando lo arregles, comenta en el issue y ciérralo.
