# 📐 Reglas del código

Para que todos los módulos se vean y funcionen igual. **Si tienes dudas, copia lo que ya está hecho en Roles o Centros de acopio.**

## 1. Nombres de archivos
Estilo de la profesora, todo en minúsculas y con sufijo completo:

| Qué | Ejemplo |
|---|---|
| Carpeta del módulo | `rolcomponent/` |
| Listar / Registrar / Editar / Buscar | `rollistcomponent` · `rolinsertcomponent` · `rolupdatecomponent` · `rolbuscarcomponent` |
| Servicio | `services/rolservice.ts` |
| Modelos (igual que el DTO del backend) | `models/RolDTOInsert.ts` · `models/RolDTOList.ts` |

⚠️ **Cada uno crea solo sus archivos.** En `app.routes.ts` y `menucomponent.html` escribe **solo dentro de tu bloque comentado** (`// ---------- Jhon: entregas ----------`).

## 2. Siempre `cdr.detectChanges()` (proyecto *zoneless*)
Angular 21 no actualiza la pantalla solo. Después de cada `subscribe`:
```ts
this.cS.list().subscribe(data => {
  this.dataSource.data = data;
  this.cdr.detectChanges();   // 👈 sin esto la tabla no se pinta
});
```

## 3. Notificaciones con colores del equipo
Copia este método en tu componente:
```ts
notificar(texto: string, tipo: 'exito' | 'advertencia' | 'error'): void {
  this.snackBar.open(texto, 'Cerrar', {
    duration: 4000,
    horizontalPosition: 'right',
    verticalPosition: 'top',
    panelClass: ['noti-' + tipo],
  });
}
```
| Tipo | Color | Cuándo | Ejemplo |
|---|---|---|---|
| `exito` | 🟢 verde | La acción salió bien | "Se registró correctamente!!!" |
| `advertencia` | 🟠 naranja | Falta completar datos | "Los campos son obligatorios!!" |
| `error` | 🔴 rojo | Falló el backend | "No se pudo eliminar el centro de acopio" |

Para errores, muestra el mensaje del backend si viene: `err.error?.message ?? 'Mensaje por defecto'`.

## 4. Eliminar siempre con confirmación
Se hace **dentro del list component** con un `ng-template` y `MatDialog`:
```ts
@ViewChild('dialogEliminar') dialogEliminar!: TemplateRef<any>;

eliminar(item: any): void {
  this.dialog.open(this.dialogEliminar, { data: item, width: '440px' })
    .afterClosed().subscribe(ok => { if (ok) this.borrar(item.id); });
}
```
```html
<ng-template #dialogEliminar let-item>
  <div class="icono-eliminar"><mat-icon>delete</mat-icon></div>
  <h2 mat-dialog-title>¿Eliminar {{ item.nombre }}?</h2>
  <mat-dialog-content><p class="texto-dialogo">Esta acción no se puede deshacer.</p></mat-dialog-content>
  <mat-dialog-actions align="end" class="acciones-dialogo">
    <button mat-stroked-button [mat-dialog-close]="false" cdkFocusInitial>Cancelar</button>
    <button mat-flat-button class="btn-confirmar" [mat-dialog-close]="true">Eliminar</button>
  </mat-dialog-actions>
</ng-template>
```

## 5. Formularios
- Formularios reactivos (`FormBuilder` + `Validators`). Ojo: es `[formGroup]`, no `[formBuilder]`.
- **Al registrar no envíes el id** (Hibernate falla con id 0).
- Los combos (`mat-select`) se llenan con el servicio de la otra tabla, **nunca con datos inventados**.
- En las tablas muestra **nombres**, no IDs.

## 6. Estilo visual
- Usa Angular Material para todo (tablas, botones, formularios).
- Colores y fuentes salen de las variables `--eco-*` de `styles.css`. No pongas colores sueltos.
- Fuentes: **Playfair Display** (títulos), **Lato** (texto), **Roboto Mono** (números, con la clase `.mono`).
- Tablas con `mat-paginator` y mensaje cuando no hay registros (`*matNoDataRow`).
