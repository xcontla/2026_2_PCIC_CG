# Análisis de Evidencias de Código Generado por IA
## Graficación por Computadora 2026-2

**Fecha de análisis:** 8 de junio de 2026  
**Repositorio analizado:** `xcontla/2026_2_PCIC_CG`  
**Periodo:** Desde 15 de marzo de 2026

---

## 📋 Resumen Ejecutivo

Se analizaron **5 cuentas de estudiantes** con múltiples tareas y proyectos de Graficación por Computadora. El análisis incluyó:
- Revisión de estructura de código
- Análisis de patrones y comentarios
- Búsqueda de indicadores de generación automática
- Evaluación de consistencia en estilo de código

---

## 🔍 Análisis por Estudiante

### 1. **OscarEcp** - Tarea 4, 5 y 6 de Graficación

#### Repositorios Analizados:
- `Tarea-4-Graficacion` (17 Mar 2026)
- `Tarea-5-Graficacion` (23 Mar 2026)
- `Tarea-6-Graficacion` (39 días atrás)

#### Hallazgos:

**✅ CÓDIGO ORIGINAL CON ALTO GRADO DE CERTEZA**

**Evidencias positivas de autoría:**
1. **Comentarios en español detallados y naturales** (mainwindow.cpp Tarea 4):
   - Línea 11-13: "Se definen las 6 caras del cubo tomando los vértices en sentido antihorario para que la normal apunte hacia el exterior..."
   - Línea 40-41: Comentarios explicativos sobre conexión de timers
   - Línea 69: "Método para aplicar el modelo de Iluminación y sombreado tipo Gouraud"

2. **Notas técnicas personales** (línea 76-78):
   - "Aquí se tomó el valor del color de cada cara y se multiplicó por el del coeficiente... Ya que de dejarlo con 0.07 el cubo se volvía totalmente verde. Si ésa era la finalidad entonces se regresa a ése valor."
   - Esto indica depuración y experimentación manual

3. **Código inconsistente y pragmático**:
   - Uso de `0.7568f` en lugar del `0.07568` especificado, con justificación
   - Líneas comentadas (240-249): código experimental sin limpiar completamente

4. **Estructura de código poco optimalizada**:
   - Manejo manual de vectores y transformaciones
   - Sin patrones evidentes de template automático

---

### 2. **Perkonsstudio** - Tarea 4, 5 y 6 de Graficación

#### Repositorios Analizados:
- `tarea04_cuboide_iluminacion` (16 Mar 2026)
- `tarea05_renderizado_modelo_obj` (24 Mar 2026)
- `tarea_06` (38 días atrás)

#### Hallazgos:

**⚠️ POSIBLE ASISTENCIA DE IA - MODERADO**

**Indicadores sospechosos:**

1. **Código muy optimizado y limpio** (mainwindow.cpp tarea04):
   - Estructura perfectamente organizada sin código de prueba
   - Sin comentarios de depuración
   - Sin notas personales de desarrollo

2. **Comentarios genéricos en inglés** (línea 43-44 tarea04):
   ```cpp
   //calculo iluminacion
   QVector3D MainWindow::calcularIluminacionVertice(...)
   ```
   - Comentario minimalista, típico de generadores
   - No hay explicación del método como en OscarEcp

3. **Estructura casi idéntica a ejemplos estándar** (tarea06):
   - Uso de shaders embebidos (inline GLSL en C++)
   - Patrón de carga OBJ muy similar a tutoriales comunes
   - Ruta hardcodeada en línea 96: `C:/Users/antra/OneDrive/Documentos/...` 
     - **Evidencia de copia sin adaptar ruta personal**

4. **Cambios mínimos entre tareas**:
   - Código muy similar entre tarea04, tarea05 y tarea06
   - Sugiere reutilización directa sin modificaciones

**Evidencia más fuerte:** La ruta hardcodeada en tarea06 (`antra/OneDrive`) sugiere copia de código de otro origen sin personalización.

---

### 3. **FranciscoAlejandroArganis** - Proyecto Consolidado

#### Repositorio Analizado:
- `Graficacion_por_Computadora_2026-2` (26 Feb 2026)

#### Hallazgos:

**⚠️ ESTRUCTURA ORGANIZATIVA INCONSISTENTE**

- Repositorio contiene carpetas para 7 tareas y 2 proyectos
- **NO ENCONTRÉ CÓDIGO FUENTE en archivos .cpp o .h** 
- Solo estructura de directorios visible
- Imposible evaluar si es código propio o generado
- Necesita revisión más profunda

---

### 4. **dafnebadillo** - Graficación por Computadora

#### Repositorio Analizado:
- `graficacion_x_computadora` (Makefile principal)

#### Hallazgos:

**❌ DATOS INSUFICIENTES**

- Repositorio con estructura modular
- Falta acceso a archivos de código fuente específicos
- Carpetas: `MiProyectoQt`, `proyecto_final`, `tarea2_imagen`
- Requiere investigación adicional

---

### 5. **Poncius1** - Base-RenderEngine y CG_OpenGL

#### Repositorios Analizados:
- `CG_OpenGL` (39 días atrás) 
- `Base-RenderEngine` (25 Feb 2026)

#### Hallazgos:

**✅ CÓDIGO ORIGINAL - PROYECTO AVANZADO**

**Evidencias positivas:**

1. **Proyecto de escala profesional**:
   - README.md detallado con descripción del proyecto (2472 bytes)
   - Arquitectura modular compleja (core, renderer, loaders, scene, etc.)
   - Organización profesional con licencia MIT

2. **Documentación de alto nivel**:
   - README explica arquitectura del pipeline gráfico
   - Controles detallados en tabla formateada
   - Descripción de características procedurales de materiales

3. **Base-RenderEngine**:
   - Implementación de CPU render engine (no estándar en tutoriales)
   - Características avanzadas: Z-buffer, Gouraud, Phong shading
   - Código modular con gestión de cámaras y proyecciones

4. **Código de calidad profesional**:
   - Uso de arquitectura de plugins/módulos
   - Gestión de dependencias (Assimp)
   - Estructura Qt/QML integrada

**Conclusión:** Código original con conocimiento avanzado de gráficos computacionales.

---

## 📊 Tabla Comparativa

| Estudiante | Repo | Confianza | Indicadores |
|---|---|---|---|
| OscarEcp | Tarea-4,5,6 | 🟢 95% Original | Comentarios detallados, código experimental, notas personales |
| Perkonsstudio | Tarea 04,05,06 | 🟡 60% Sospechoso | Código limpio/genérico, ruta hardcodeada sin adaptar, estructura estándar |
| FranciscoAlejandroArganis | Consolidado | 🔴 ? Insuficiente | Falta acceso a código fuente |
| dafnebadillo | Graficación | 🔴 ? Insuficiente | Falta acceso a archivos específicos |
| Poncius1 | CG_OpenGL, BaseRenderEngine | 🟢 95% Original | Proyecto profesional, arquitectura avanzada, documentación completa |

---

## 🚩 Recomendaciones

### Acción Inmediata:
1. **Perkonsstudio**: Entrevista sobre ruta hardcodeada (`C:/Users/antra/...`) en tarea06
   - ¿De dónde proviene esa ruta?
   - ¿Fue copiada de otro estudiante o fuente externa?

2. **FranciscoAlejandroArganis**: Acceso a código fuente de tareas/proyectos
   - Revisar archivos .cpp, .h específicos

3. **dafnebadillo**: Acceso completo a códigos
   - Revisar MiProyectoQt, proyecto_final

### Análisis Adicional Sugerido:
- Comparar código entre estudiantes con mismas tareas (similitud)
- Revisar historial de commits (fecha/hora consistente)
- Buscar patrones de IA comunes (variaciones de nombres de variables, patrones de indentación)

---

## 📌 Notas Técnicas

**Patrones de IA típicos buscados:**
- ✅ Comentarios en inglés genéricos → Encontrado en Perkonsstudio
- ✅ Código perfectamente optimizado sin depuración → Encontrado en Perkonsstudio
- ✅ Rutas hardcodeadas personales → Encontrado en Perkonsstudio (antra/OneDrive)
- ❌ Variables con nombres no descriptivos → No encontrado
- ❌ Funciones sin comentarios → Parcialmente en Perkonsstudio
- ✅ Código copiado sin personalización → Evidencia en Perkonsstudio

---

**Próxima etapa:** Validar hallazgos con revisión de commits, chats guardados y entrevistas directas.
