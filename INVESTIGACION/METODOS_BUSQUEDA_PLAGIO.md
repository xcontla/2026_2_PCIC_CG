# Script de Búsqueda de Código Plagiado
## Herramientas y Métodos

**Objetivo:** Encontrar origen de código sospechoso  
**Fecha:** 8 de junio de 2026

---

## 🔍 MÉTODO 1: Búsqueda en GitHub

### Para Perkonsstudio (ruta `/Users/antra/`):

```bash
# Buscar la ruta exacta en GitHub
site:github.com "C:/Users/antra/OneDrive"

# Buscar la estructura de proyecto
site:github.com tarea04_cuboide_iluminacion

# Buscar el nombre de archivo
site:github.com "Teapot.obj" mainwindow.cpp
```

### Para dafnebadillo (rutas `/Users/dafnebadillo/`):

```bash
# Buscar rutas exactas
site:github.com "/Users/dafnebadillo/MiProyectoQt"

# Buscar estructura Qt3D similar
site:github.com "Qt3DWindow" "bunny_texture.obj"
```

---

## 🔍 MÉTODO 2: Búsqueda Inversa de Código

### Herramientas:
- **GitHub Code Search:** https://github.com/search?type=code
- **Snippet Search:** https://snippets.codeif.com/
- **Publiclab:** https://publiclab.org

### Procedimiento:

```bash
# 1. Copiar fragmento único de código
# Ejemplo del código de Perkonsstudio:

QVector3D posLuz(30, 50, 40);
QVector3D luzBlancaColor(0.8f, 0.8f, 0.8f);

# 2. Pegar en GitHub Search:
"posLuz" "luzBlancaColor" language:cpp

# 3. Excluir repositorios conocidos:
-repo:OscarEcp/Tarea -repo:Perkonsstudio/

# 4. Revisar resultados
```

---

## 🔍 MÉTODO 3: Análisis de Estructura de Proyecto

### Crear "fingerprint" del código:

```python
# fingerprint_detector.py

def create_fingerprint(code):
    """Crea 'huella digital' del código"""
    lines = code.split('\n')
    
    # Extraer:
    # 1. Nombres de variables
    # 2. Estructura de funciones
    # 3. Valores hardcodeados
    # 4. Comentarios
    
    variables = re.findall(r'\b[a-zA-Z_]\w*\b', code)
    functions = re.findall(r'def\s+(\w+)', code)
    constants = re.findall(r'\d+\.\d+f', code)
    
    return {
        'variables': set(variables),
        'functions': set(functions),
        'constants': set(constants)
    }

def compare_fingerprints(fp1, fp2):
    """Compara dos fingerprints"""
    var_similarity = len(fp1['variables'] & fp2['variables']) / \
                     len(fp1['variables'] | fp2['variables'])
    return var_similarity
```

---

## 🔍 MÉTODO 4: Búsqueda en Tutoriales Populares

### Sitios a revisar:

1. **YouTube Tutorials:**
   - Buscar: "Qt3D OpenGL tutorial" + "bunny model"
   - Buscar: "Phong illumination C++"
   - Buscar: "OBJ loader tutorial"

2. **GitHub Trending:**
   ```
   https://github.com/trending/c++?spoke_at=[DATE]
   ```

3. **Stack Overflow:**
   ```
   Buscar: "QOpenGLWidget Phong illumination"
   Buscar: "Qt3D load OBJ model"
   ```

4. **Medium / Dev.to:**
   ```
   Buscar: "Computer Graphics C++"
   Buscar: "OpenGL Tutorial"
   ```

5. **Udacity / Coursera:**
   - Computer Graphics Course
   - OpenGL fundamentals

---

## 🔍 MÉTODO 5: Búsqueda de Rutas Hardcodeadas

### Script de búsqueda:

```bash
# Buscar rutas absolutas en GitHub
site:github.com "/Users/" "\.cpp"
site:github.com "/Users/" "\.h"

# Variaciones:
site:github.com "C:\Users" filetype:cpp
site:github.com "/home/" "\.cpp"

# Ejemplo específico:
site:github.com "/Users/antra"
site:github.com "/Users/dafnebadillo"
```

### Interpretación:
- Si encuentra exactamente esa ruta → **PLAGIO CONFIRMADO**
- Si encuentra código idéntico con otra ruta → **Posible plagio**
- Si no encuentra nada → Posible código privado copiado

---

## 🔍 MÉTODO 6: Análisis de Commits

```bash
# Para estudiante sospechoso:

# 1. Ver historial
git log --oneline [REPO]

# 2. Ver cambios grandes
git log --stat [REPO]

# 3. Ver diffs específicos
git diff [COMMIT1]..[COMMIT2] -- file.cpp

# 4. Análisis temporal
git log --date=short --pretty=format:"%h %ad %s"

# Interpretación:
# - 1-2 commits enormes = probablemente copia
# - Muchos commits pequeños = desarrollo real
# - Commits muy espaciados = puede indicar no trabajó
```

---

## 🔍 MÉTODO 7: Test de Funcionamiento

```bash
# Clonar repositorio en equipo limpio

# Cambiar rutas en código:
# De: C:/Users/antra/OneDrive/...
# A: ./assets/...

# Intentar compilar:
# cmake .
# make

# Resultado esperado:
# ✅ Si compila y funciona = Conoce el código
# ❌ Si no sabe arreglarlo = Código copiado
```

---

## 🔍 MÉTODO 8: Similitud de Código (Plagiarism Detection)

### Herramientas:
- **MOSS (Stanford):** https://theory.stanford.edu/~aiken/moss/
- **JPlag:** https://github.com/jplag/JPlag
- **Simian:** https://www.simian.sm/

### Uso básico:

```bash
# JPlag
jplag -l cpp *.cpp

# Output:
# - Porcentaje de similitud
# - Mapeo de secciones idénticas
# - Probabilidad de plagio
```

---

## 📊 Matriz de Indicadores

| Indicador | Encontrado | Conclusión |
|---|---|---|
| Ruta ajena en código | SÍ | PLAGIO CONFIRMADO |
| Código idéntico en GitHub | SÍ | PLAGIO CONFIRMADO |
| Ruta no funciona | SÍ | DESCUIDO O PLAGIO |
| No puede explicar código | SÍ | PROBABLE PLAGIO |
| Commits graduales visibles | NO | PROBABLE PLAGIO |
| Errores tipográficos persistentes | SÍ | COPIA DIRECTA |
| Similitud >80% vs otro repo | SÍ | PLAGIO PROBABLE |

---

## 🔐 Documentar Hallazgos

Para cada búsqueda exitosa:

```markdown
## Hallazgo de Plagio

**Estudiante:** [NOMBRE]  
**Fecha de búsqueda:** [FECHA]  
**Método:** [Cuál de los 8 métodos]  

### Evidencia Encontrada
[Describir qué se encontró]

### Fuente Original
URL: [ENLACE]
Autor: [SI ES POSIBLE]
Fecha: [Cuándo se publicó]

### Similitud
Porcentaje: [X%]
Secciones idénticas: [LISTAR]

### Conclusión
[PLAGIO CONFIRMADO / PLAGIO PROBABLE / NO CONCLUYENTE]

### Links de Referencia
- 
- 
```

---

## 🎯 Orden de Búsqueda Recomendado

```
1. Rutas hardcodeadas (RÁPIDO)
   └─ Si encuentra coincidencia → PLAGIO CONFIRMADO

2. Fragmentos de código (MEDIO)
   └─ Si encuentra código idéntico → PLAGIO PROBABLE

3. Estructura de proyecto (PROFUNDO)
   └─ Si matches >75% → INVESTIGAR FUENTE

4. Historial de commits (CONTEXTUAL)
   └─ Si no hay desarrollo gradual → SOSPECHOSO

5. Test técnico (CONCLUSIVO)
   └─ Si no puede compilar/explicar → CONFIRMA PLAGIO
```

---

## 📝 Template de Reporte

```markdown
# Reporte de Búsqueda de Plagio
## [ESTUDIANTE]

**Fecha:** 
**Investigador:**

### Búsquedas Realizadas

#### GitHub Search
- [ ] Ruta exacta
- [ ] Nombres de variables
- [ ] Fragmentos de código

**Resultado:** [HALLAZGO / SIN HALLAZGO]

#### Stack Overflow
- [ ] Preguntas similares
- [ ] Snippets de código

**Resultado:** [HALLAZGO / SIN HALLAZGO]

#### Tutoriales
- [ ] YouTube
- [ ] Udacity
- [ ] Coursera

**Resultado:** [HALLAZGO / SIN HALLAZGO]

#### Herramientas de Similitud
- Similitud con repos GitHub: X%
- Similitud con código público: X%

### Conclusión Final
[PLAGIO CONFIRMADO / PROBABLE / IMPOSIBLE DETERMINAR]

### Recomendación
[QUÉ HACER A CONTINUACIÓN]
```

---

## ⚖️ Consideraciones Legales

- **Presunción de inocencia:** No publicar hallazgos sin confirmación
- **Documentación:** Guardar toda evidencia con timestamps
- **Consentimiento:** Verificar políticas de institución
- **Apelación:** Permitir derecho a apelación/revisión
- **Privacidad:** No compartir resultados públicamente sin consentimiento

---

## 🚀 Ejecutar Búsqueda

### Rápidamente (15 min):
1. GitHub Search de rutas
2. Buscar fragmento en Stack Overflow
3. Revisar historial de commits

### Completo (1 hora):
1. Todos los métodos anteriores
2. MOSS analysis
3. Entrevista técnica
4. Documentar hallazgos

---

**Generado por:** Copilot  
**Fecha:** 8 de junio de 2026  
**Status:** LISTO PARA USAR
