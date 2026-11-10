# 🗺️ Hoja de ruta

El frontend tiene **45 historias de usuario** (HUF01–HUF45). Las repartimos en sprints siguiendo el **orden de las tablas por llaves foráneas**: primero las tablas que no dependen de nadie, después las que sí.

## Orden de las tablas

| Nivel | Tablas | Depende de |
|---|---|---|
| 1 | Rol · Material · TipoRecompensa | Nada |
| 2 | Usuarios · Recompensa | Rol · TipoRecompensa |
| 3 | CentroAcopio | Usuarios |
| 4 | Entrega · Canje | Usuarios, Material, CentroAcopio · Usuarios, Recompensa |

> 💡 **Nayara (Usuarios)** es clave: de su servicio dependen Centros, Entregas y Canjes.

## Sprints

### ✅ Sprint 3 — Tablas sin llaves foráneas (terminado)
| HU | Nombre | Responsable |
|---|---|---|
| HUF04–HUF08 | Registrar, listar, actualizar, eliminar y buscar roles | Dayana |
| HUF17–HUF21 | Tipos de recompensa (registrar, listar, actualizar, eliminar, buscar) | Axel |
| HUF36–HUF39 | Materiales (registrar, listar, actualizar, eliminar) | Axel |

### 🔄 Sprint 4 — Tablas con llaves foráneas y mapa (en curso: Centros ✅, el resto en avance)
| HU | Nombre | Responsable |
|---|---|---|
| HUF22 | Registrar centro de acopio con ubicación en el mapa | Dayana |
| HUF23 | Listar centros de acopio | Dayana |
| HUF24 | Actualizar centro de acopio | Dayana |
| HUF25 | Eliminar centro de acopio | Dayana |
| HUF26 | Visualizar el mapa de centros de acopio | Dayana |
| HUF09–HUF16 | Usuarios y recompensas | Nayara |
| HUF27–HUF31 | Entregas | Jhon |
| HUF32–HUF35 | Canjes | Franco |

### 🔜 Cierre — Seguridad, reportes y extras
| HU | Nombre | Responsable |
|---|---|---|
| HUF01 | Iniciar sesión (JWT) | Todos |
| HUF02 | Navegar según mi rol (menú y guards) | Todos |
| HUF03 | Landing page | Todos |
| HUF40 | Clasificar materiales con IA (Teachable Machine) | Axel |
| HUF41 | Reporte individual de impacto ambiental | Jhon |
| HUF42 | Tabla de clasificación de usuarios | Franco |
| HUF43 | Dashboard de reportes del administrador | Todos |
| HUF44 | Notificación de metas de puntos | Nayara |
| HUF45 | Notificar puntos cercanos o canjes (correo) | Franco |

> En Trello, una HU **solo pasa a su sprint cuando todas sus casillas (CA y T) están marcadas**. Las que aún tienen algo pendiente se quedan en la lista **Frontend**.

Ver el avance real en [[Estado actual]].
