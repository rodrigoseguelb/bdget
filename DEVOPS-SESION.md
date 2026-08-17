# Documentación de Sesión DevOps — bdget

**Proyecto:** `bdget` — Spring Boot 3 + Oracle + Docker + GitHub Actions + AWS EC2  
**Repositorio:** https://github.com/rodrigoseguelb/bdget  
**Rama principal:** `feature/agregar-validacion` → `main`  
**Fecha de sesión:** 2026-08-16  

---

## Índice

1. [Verificación de Git](#1-verificación-de-git)
2. [Flujo de commits y push](#2-flujo-de-commits-y-push)
3. [Workflow CI Simple creado](#3-workflow-ci-simple-creado)
4. [Corrección de permisos mvnw](#4-corrección-de-permisos-mvnw)
5. [Historial de commits de la sesión](#5-historial-de-commits-de-la-sesión)
6. [Estructura del workflow ci-simple.yml](#6-estructura-del-workflow-ci-simpleyml)
7. [Referencia de comandos](#7-referencia-de-comandos)

---

## 1. Verificación de Git

Se verificó la configuración local de Git y el estado del repositorio.

```bash
# Ver configuración local
git config --list --local

# Resultado relevante:
# remote.origin.url=https://github.com/rodrigoseguelb/bdget.git
# branch.main.remote=origin
# branch.main.merge=refs/heads/main
```

```bash
# Estado del repositorio
git status
# On branch feature/agregar-validacion
# modified:   .bob/mcp.json
# Untracked:  diagrama-aws.drawio
```

**Observaciones:**
- Git estaba correctamente inicializado con remote `origin` apuntando a GitHub vía HTTPS.
- No había `user.name` / `user.email` a nivel local → usa configuración global.
- Rama activa: `feature/agregar-validacion`.

---

## 2. Flujo de commits y push

### Staging y primer commit

```bash
# Agregar todos los archivos al staging area
git add .

# Resultado en staging:
#   modified:   .bob/mcp.json
#   new file:   diagrama-aws.drawio

# Crear el commit
git commit -m "Primer commit"
# [feature/agregar-validacion 3b3e96f] Primer commit
# 2 files changed, 202 insertions(+), 1 deletion(-)

# Subir al repositorio remoto
git push origin feature/agregar-validacion
# To https://github.com/rodrigoseguelb/bdget.git
#    d6cbb99..3b3e96f  feature/agregar-validacion -> feature/agregar-validacion
```

---

## 3. Workflow CI Simple creado

Se creó el archivo `.github/workflows/ci-simple.yml` con **3 jobs** que no requieren Docker, DockerHub, base de datos ni AWS.

### Archivo: `.github/workflows/ci-simple.yml`

```yaml
name: CI Simple — Build & Test

on:
  push:
    branches:
      - main
      - 'feature/**'
      - 'hotfix/**'
  pull_request:
    branches:
      - main
      - 'feature/**'

jobs:

  # FEATURE 1: compilar el proyecto con Maven
  feature-build:
    name: "Feature 1 · Compilar proyecto"
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'
          cache: maven
      - name: Dar permisos de ejecución al Maven Wrapper
        run: chmod +x mvnw
      - name: Compilar sin ejecutar tests
        run: ./mvnw clean compile -q
      - name: Verificar JAR compilable (package sin tests)
        run: ./mvnw package -DskipTests -q
      - name: Reportar tamaño del JAR generado
        run: |
          JAR=$(find target -name "*.jar" ! -name "*sources*" | head -1)
          echo "✅ JAR generado: $JAR"
          ls -lh "$JAR"

  # FEATURE 2: ejecutar tests unitarios y publicar reporte JaCoCo
  feature-tests:
    name: "Feature 2 · Tests unitarios + cobertura JaCoCo"
    runs-on: ubuntu-latest
    needs: feature-build
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'
          cache: maven
      - name: Dar permisos de ejecución al Maven Wrapper
        run: chmod +x mvnw
      - name: Ejecutar tests y generar reporte JaCoCo
        run: ./mvnw test -q
      - name: Mostrar resumen de tests en el log
        if: always()
        run: |
          find target/surefire-reports -name "*.txt" -exec cat {} \; 2>/dev/null \
            || echo "No se encontraron reportes Surefire"
      - name: Subir reporte JaCoCo como artefacto
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: jacoco-report
          path: target/site/jacoco/
          retention-days: 7

  # HOTFIX: escanear credenciales expuestas en el código fuente
  hotfix-security-scan:
    name: "Hotfix · Escaneo de credenciales expuestas"
    runs-on: ubuntu-latest
    needs: feature-build
    steps:
      - uses: actions/checkout@v4
      - name: Verificar que application.properties usa placeholders
        run: |
          FILE="src/main/resources/application.properties"
          if grep -qE 'jdbc:[a-zA-Z]+://[^<]' "$FILE"; then
            echo "❌ FALLO: URL JDBC real encontrada"
            exit 1
          fi
          if grep -qP 'password\s*=\s*(?!<)[^\s]' "$FILE"; then
            echo "❌ FALLO: Contraseña real encontrada"
            exit 1
          fi
          echo "✅ OK: application.properties solo tiene placeholders seguros."
      - name: Buscar secretos hardcodeados en src/
        run: |
          FOUND=0
          if grep -rn --include="*.java" \
               -E '(password|secret|token|apikey)\s*=\s*"[^"]+"' src/; then
            FOUND=1
          fi
          if [ "$FOUND" -eq 0 ]; then
            echo "✅ OK: No se encontraron credenciales hardcodeadas."
          else
            echo "❌ FALLO: Credenciales hardcodeadas detectadas."
            exit 1
          fi
```

### Diagrama del pipeline

```
push/PR a feature/** o main
          │
          ▼
   feature-build          ← Job 1 (Feature 1)
   Compila + genera JAR
          │
    ┌─────┴──────┐
    ▼            ▼
feature-tests   hotfix-security-scan
(Feature 2)     (Hotfix)
Tests + JaCoCo  Scan credenciales
```

### Commit del workflow

```bash
git add .github/workflows/ci-simple.yml
git commit -m "ci: agrega workflow CI simple con build, tests y escaneo de seguridad"
git push origin feature/agregar-validacion
# [feature/agregar-validacion 78f1e58]
```

---

## 4. Corrección de permisos mvnw

### Error encontrado en GitHub Actions

```
Run ./mvnw clean compile -q
/home/runner/work/_temp/301127b1-d2c8-4a6e-a14a-71b67f49a36d.sh: line 1: ./mvnw: Permission denied
Error: Process completed with exit code 126.
```

### Causa

El runner de Linux (`ubuntu-latest`) no preserva el bit de ejecución del archivo `mvnw` al hacer `checkout`. Es necesario otorgarlo explícitamente antes de usarlo.

### Solución aplicada

Se agregó el paso `chmod +x mvnw` **antes de cada llamada a `./mvnw`** en los jobs `feature-build` y `feature-tests`:

```yaml
- name: Dar permisos de ejecución al Maven Wrapper
  run: chmod +x mvnw
```

### Commit del fix

```bash
git add .github/workflows/ci-simple.yml
git commit -m "fix: agrega chmod +x mvnw en los jobs del workflow CI"
git push origin feature/agregar-validacion
# [feature/agregar-validacion aa8e72d]
# To https://github.com/rodrigoseguelb/bdget.git
#    78f1e58..aa8e72d  feature/agregar-validacion -> feature/agregar-validacion
```

---

## 5. Historial de commits de la sesión

| Hash | Mensaje | Fecha | Autor |
|------|---------|-------|-------|
| `aa8e72d` | fix: agrega chmod +x mvnw en los jobs del workflow CI | 2026-08-16 | Rodrigo Seguel Breskovic |
| `78f1e58` | ci: agrega workflow CI simple con build, tests y escaneo de seguridad | 2026-08-16 | Rodrigo Seguel Breskovic |
| `3b3e96f` | Primer commit | 2026-08-16 | Rodrigo Seguel Breskovic |
| `d6cbb99` | Agregar @Valid en POST y PUT del StudentController para activar validaciones del modelo | 2026-08-11 | Rodrigo Seguel Breskovic |
| `75734d0` | Primer commit iniciando el proyecto | 2026-08-11 | Rodrigo Seguel Breskovic |

```bash
# Ver historial completo
git log --oneline --all
```

---

## 6. Estructura del workflow ci-simple.yml

### Jobs y responsabilidades

| Job | Tipo | Depende de | Qué hace | Sin necesitar |
|-----|------|-----------|----------|---------------|
| `feature-build` | Feature 1 | — | Compila el proyecto con Maven, genera el JAR | DB / Docker / AWS |
| `feature-tests` | Feature 2 | `feature-build` | Corre los 12 tests, genera reporte JaCoCo y lo sube como artefacto | DB / Docker / AWS |
| `hotfix-security-scan` | Hotfix | `feature-build` | Verifica que no haya credenciales reales en `application.properties` ni hardcodeadas en el código Java | DB / Docker / AWS |

### Triggers del workflow

| Evento | Ramas |
|--------|-------|
| `push` | `main`, `feature/**`, `hotfix/**` |
| `pull_request` | `main`, `feature/**` |

### Artefactos generados

- **`jacoco-report`** — reporte HTML de cobertura de código, disponible en:  
  `GitHub → Actions → (ejecución) → Artifacts → jacoco-report`  
  Retención: 7 días.

---

## 7. Referencia de comandos

### Git — comandos usados en la sesión

```bash
# Verificar configuración local
git config --list --local

# Ver estado del repositorio
git status

# Agregar todos los archivos al staging
git add .

# Agregar archivos específicos
git add .bob/mcp.json diagrama-aws.drawio

# Crear commit
git commit -m "mensaje del commit"

# Subir rama al remoto
git push origin feature/agregar-validacion

# Copiar un commit de otra rama (cherry-pick)
git cherry-pick <hash>

# Ver historial resumido
git log --oneline -5
git log --oneline --all

# Ver ramas locales y remotas
git branch -a

# Cambiar de rama
git checkout feature/agregar-validacion
```

### Maven — comandos útiles

```bash
# Compilar el proyecto
./mvnw clean compile

# Generar JAR sin ejecutar tests
./mvnw package -DskipTests

# Ejecutar todos los tests
./mvnw test

# Ejecutar una clase de test específica
./mvnw test -Dtest=StudentControllerTest

# Ejecutar un test específico
./mvnw test -Dtest=StudentControllerTest#testCreateStudent

# Compilar + tests + reporte JaCoCo (todo en uno)
./mvnw clean package

# Ver reporte de cobertura (macOS)
open target/site/jacoco/index.html
```

### Workflow — cómo dispararlo manualmente

El workflow `ci-simple.yml` se dispara automáticamente con cualquier `push` a las ramas:

```bash
# Push a feature branch → dispara el workflow
git push origin feature/agregar-validacion

# Push a main → también dispara el workflow
git push origin main
```

Para verlo en GitHub:  
`https://github.com/rodrigoseguelb/bdget/actions`

---

*Generado durante sesión DevOps — proyecto bdget*
