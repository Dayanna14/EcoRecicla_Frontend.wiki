# 📊 Estado actual

*Actualizado: 10/11/2026*

**Leyenda:** ✅ terminado · 🔄 en avance · ⏳ pendiente · ⚠️ con problema

## Resumen

| Estado | Cantidad |
|---|---|
| ✅ Terminadas | 17 HU (Sprint 3 y Sprint 4 en Trello) |
| 🔄 En avance | HUF03, HUF17, HUF27–HUF29, HUF31, HUF36, HUF40, HUF43 |
| ⏳ Pendientes | El resto (login, usuarios, recompensas, canjes, reportes) |

## Por integrante

### Dayana — Roles y Centros de acopio
| HU | Estado | Nota |
|---|---|---|
| HUF04–HUF08 Roles | ✅ | CRUD completo + buscar por nombre |
| HUF22 Registrar centro con mapa | ✅ | Clic en el mapa + dirección con Nominatim + operador |
| HUF23 Listar centros | ✅ | Filtro por estado y horario |
| HUF24 Actualizar centro | ✅ | Pin del mapa arrastrable |
| HUF25 Eliminar centro | ✅ | Con diálogo de confirmación |
| HUF26 Mapa para el reciclador | ✅ | Leaflet + ubicación + "Cómo llegar" |
| HUF03 Landing page | 🔄 | Prototipo de Figma en el home. Falta el botón de login (HUF01) |

### Axel — Tipos de recompensa, Materiales e IA
| HU | Estado | Nota |
|---|---|---|
| HUF18–HUF21 Tipos de recompensa | ✅ | Incluye ranking con gráfico de torta |
| HUF37–HUF39 Materiales | ✅ | Incluye ranking con gráfico de barras |
| HUF17 / HUF36 Registrar | 🔄 | Falta probar con JWT |
| HUF40 Clasificador con IA | ⚠️ | Falta subir el modelo a `public/modelo/` — ver [issue #2](https://github.com/Dayanna14/EcoRecicla_Frontend/issues/2) |

### Jhon — Entregas
| HU | Estado | Nota |
|---|---|---|
| HUF27–HUF29, HUF31 Entregas | ⚠️ | Primera versión subida. Hay 5 correcciones — ver [issue #1](https://github.com/Dayanna14/EcoRecicla_Frontend/issues/1) |
| HUF30, HUF41 | ⏳ | |

### Nayara — Usuarios y Recompensas
| HU | Estado | Nota |
|---|---|---|
| HUF09–HUF16 | ⏳ | Ya están los modelos y servicios (`usuariosservice`, `recompensaservice`). Faltan las pantallas |
| HUF44 | ⏳ | |

### Franco — Canjes
| HU | Estado | Nota |
|---|---|---|
| HUF32–HUF35, HUF42, HUF45 | ⏳ | Sin avances en su rama todavía |

### Todos
| HU | Estado | Nota |
|---|---|---|
| HUF01 Login · HUF02 Menú por rol | ⏳ | Interceptor JWT y guards |
| HUF43 Dashboard de reportes | 🔄 | Ya hay rankings de materiales y tipos de recompensa |

## ⚠️ Pendientes del backend que afectan al frontend
- El campo de puntos de Entrega se llama `puntosGeneredos` (con errata). El front debe usar ese nombre o corregirlo en el backend.
- HUF42 necesita un endpoint de ranking de usuarios.
- HUF45 necesita un servicio de envío de correo.

Ver el plan completo en [[Hoja de ruta]].
