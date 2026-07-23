---
tags:
- meta
- referencia
- convenciones
---

# 📋 Convenciones del Vault

Guía de referencia rápida para mantener la consistencia.

---

## 📝 Nombres de Archivos

### Formato Estándar
```
YYYY-MM-DD-descripcion-minuscula.md
```

### Ejemplos Correctos
✅ `2026-03-06-analisis-requisitos.md`  
✅ `2026-02-25-modelo-entidad-relacion.md`  
✅ `2026-03-01-quiz-1.md`  

### Ejemplos Incorrectos
❌ `Análisis Requisitos.md` (sin fecha, espacios)  
❌ `2026-03-06 - Análisis.md` (espacios alrededor del guión)  
❌ `Análisis Requisitos 2026-03-06.md` (fecha al final)  

---

## 🏷️ Tags (Etiquetas)

### Estructura de Tags
```yaml
tags: [categoria, subtema, curso-si-aplica]
```

### Tags por Categoría

#### Universidad
```yaml
# EIF208 - Comunicaciones y Redes
tags: [universidad, redes, eif208]

# EIF209 - Programación IV
tags: [universidad, programacion, eif209]

# EIF210 - Ingeniería de Sistemas I
tags: [universidad, ingenieria-sistemas, eif210]

# EIF211 - Bases de Datos
tags: [universidad, bases-datos, eif211]

# EIF212 - Sistemas Operativos
tags: [universidad, sistemas-operativos, eif212]
```

#### Otros Tipos
```yaml
# Conceptos
tags: [concepto, tema-relacionado]

# Proyectos
tags: [proyecto, nombre-proyecto]

# Recursos
tags: [recurso, tipo-recurso]

# Diario
tags: [diario]

# MOCs
tags: [moc, tema]

# Dashboard
tags: [dashboard, indice]
```

---

## 📄 Frontmatter Estándar

Todas las notas deben iniciar con:

```yaml
---
moc: "[[moc]]"
tags: [curso, tipo]
---
```

### Ejemplos

**Nota de clase:**
```yaml
---
moc: "[[eif211-bases-de-datos/moc]]"
tags: [eif211, clase]
---
```

**Nota de concepto:**
```yaml
---
moc: "[[eif211-bases-de-datos/moc]]"
tags: [eif211, concepto]
---
```

**MOC:**
```yaml
---
tags: [moc, eif211]
---
```

---

## 🔗 Wikilinks

### Sintaxis
```
[[nombre-del-archivo]]
[[nombre-del-archivo|texto personalizado]]
[[nombre-del-archivo#seccion]]
```

### Ejemplos

```markdown
El [[2026-02-16-modelo-entidad-relacion]] es fundamental.

Ver [[eif211-bases-de-datos/moc|Mapa de BD]].

Lee más en [[2026-02-19-sistema-operativo#Capas del Sistema]].
```

### Cuándo Usarlos
✅ Para conectar conceptos relacionados  
✅ Para enlazar clases con MOCs  
✅ Para referencias a documentos  
❌ NO para enlaces externos (usa URLs normales)  

---

## 📁 Estructura de Carpetas

```
vault/
├── 00-dashboard/
│   ├── {{date}}-quick-note.md
│   └── convenciones.md
│
├── 01-mocs/
│   ├── moc-universidad-2026.md
│   └── moc-vida-personal.md
│
├── 02-universidad/
│   ├── eif208/           # Comunicaciones y Redes
│   │   ├── moc.md
│   │   ├── 26-02-2026-clase-2.md
│   │   └── ... (notas planas)
│   ├── eif209/           # Programación IV
│   ├── eif210/           # Ingeniería de Sistemas I
│   ├── eif211/           # Bases de Datos
│   ├── eif212/           # Sistemas Operativos
│   ├── eifXXX/           # Ingeniería de Sistemas II
│   ├── siprocu/
│   ├── uea-tutorias/
│   ├── japan/
│   ├── projects/
│   ├── aegis/
│   └── stacklens/
│
├── 03-conceptos/
│   ├── moc-conceptos.md
│   ├── understanding-distributed-systems/
│   ├── x86_64-linux/
│   │   └── moc-linux.md
│   │   └── ...
│
├── 07-excalidraw/
├── 08-calcurse/
├── templates/            # Plantillas para nuevas notas
│   ├── clase.md
│   ├── concepto.md
│   ├── tarea.md
│   └── moc.md
│
└── Source/               # Imágenes adjuntas
```

---

## ✏️ Escribiendo Notas

### Estructura Recomendada

```markdown
---
moc: "[[moc]]"
tags: [curso, tipo]
---

# Título Principal

## Contenido
- Punto importante
- [[link a concepto relacionado]]
```

### Tips de Redacción
- Usa encabezados jerárquicos correctamente
- Conecta con `[[wikilinks]]` cuando sea relevante
- Mantén las notas enfocadas
- Agrega ejemplos cuando sea posible
- Usa las plantillas en `templates/` con el plugin de Plantillas de Obsidian

---

## 🔄 Mantenimiento Regular

### Semanal
- [ ] Agrega nuevas notas de clases
- [ ] Actualiza MOCs si es necesario
- [ ] Revisa wikilinks rotos

### Mensual
- [ ] Archiva notas antiguas en `99-archivadas/`
- [ ] Revisa y actualiza conceptos
- [ ] Verifica consistencia de nombres

### Al Crear Nuevas Notas
- [ ] Usa formato `YYYY-MM-DD-slug.md`
- [ ] Agrega frontmatter con tags
- [ ] Conecta con wikilinks relevantes
- [ ] Actualiza MOC correspondiente

---

## 🚫 Errores Comunes a Evitar

| Error | Corrección |
|-------|-----------|
| Espacios en nombres | Usar guiones: `tema-importante` |
| Mayúsculas en slug | Todo minúscula: `analisis-requisitos` |
| Frontmatter incorrecto | Copiar ejemplo de nota existente |
| Sin wikilinks | Conectar 2-3 conceptos relevantes |
| Tags inconsistentes | Usar tags de referencia (arriba) |
| Archivos sin fecha | Siempre incluir `YYYY-MM-DD` al inicio |

---

## 📚 Referencias

- **MOC Universidad:** [[moc-universidad-2026]]
- **Plantillas:** [[templates/clase]]

---

## ✅ Checklist para Nuevas Notas

Antes de guardar una nota nueva:

- [ ] Nombre correcto: `YYYY-MM-DD-slug.md`
- [ ] Frontmatter con `moc` y `tags`
- [ ] Título descriptivo con `#`
- [ ] Conectada con MOC correspondiente
- [ ] Al menos 1-2 wikilinks

---

*Documento de referencia - 2026-03-06*
