# Prácticas Hands-On: IAM en Google Cloud
## Custom Roles, Condiciones, Service Accounts e Impersonación

---

## Introducción y Objetivos

### Objetivo del Lab
Poner en práctica los conceptos de **Gestión de Servicios y Recursos en GCP** trabajando directamente con IAM sobre tu propio proyecto:

**Práctica 1 — Custom Roles y gestión de usuarios**
- ✅ Leer la jerarquía de recursos y la *allow policy* de un proyecto (`version`, `etag`, `bindings`)
- ✅ Crear un **custom role** a partir de permisos concretos (YAML + `gcloud`)
- ✅ Añadir un usuario (un compañero) al proyecto y asignarle el rol
- ✅ Comprobar qué puede y qué no puede hacer (mínimo privilegio)
- ✅ Convertir el acceso en **temporal** con una **IAM Condition** (policy version 3)
- ✅ Diagnosticar accesos con **Policy Troubleshooter**

**Práctica 2 — Service Accounts**
- ✅ Crear una **service account** dedicada con permisos mínimos sobre BigQuery
- ✅ Acceder a BigQuery con el **SDK de Python** usando **ADC + impersonación** (sin claves)
- ✅ **Asignar la service account a una VM** y consumir BigQuery desde dentro sin credenciales
- ✅ Entender por qué las **claves JSON** están bloqueadas por defecto en las organizaciones nuevas

### Escenario
Eres el administrador de la plataforma de datos de una empresa ficticia. Un analista externo (tu compañero) necesita **gestionar buckets** durante el curso, pero **no debe leer ni escribir objetos**. Además, una aplicación de informes tiene que **leer datos de BigQuery** sin que nadie maneje credenciales de larga duración.


## Prerequisitos y Setup del Entorno

### Requisitos
- Cuenta Google Cloud con billing habilitado (vale la cuenta de prueba o los créditos educativos)
- Un proyecto propio en el que seas **Owner**
- **Un compañero** con otra cuenta de Google (Práctica 1). Si trabajas solo, usa una segunda cuenta de Gmail tuya
- Navegador con acceso a **Cloud Shell** (todo el lab se hace desde Cloud Shell; no hace falta instalar nada en local)

> **Nota sobre organizaciones:** con una cuenta personal de Gmail tu proyecto **no tiene organización**. Por eso los custom roles se crean **a nivel de proyecto** ( a nivel de organización, es lo recomendable en empresa). Las partes que necesitan organización están marcadas como opcionales.


### Configurar el Entorno en Cloud Shell

Abre **Cloud Shell** desde la consola (icono `>_` arriba a la derecha) y ejecuta:

```bash
# ─── Variables de configuración ───
export PROJECT_ID=$(gcloud config get-value project)
export PROJECT_NUMBER=$(gcloud projects describe $PROJECT_ID --format='value(projectNumber)')
export REGION=us-central1
export ZONE=us-central1-a
export ALUMNO=$(gcloud config get-value account)

# IMPORTANTE: reemplazar con el correo de tu compañero
export COMPANERO=companero@gmail.com

# Verificar
echo "Proyecto: $PROJECT_ID ($PROJECT_NUMBER)"
echo "Yo:        $ALUMNO"
echo "Compañero: $COMPANERO"
```

Si `PROJECT_ID` sale vacío, selecciona el proyecto:

```bash
gcloud projects list
gcloud config set project TU_PROYECTO
```

Guarda las variables para no perderlas si se reinicia Cloud Shell:

```bash
cat >> ~/.bashrc <<EOF
# ─── Prácticas IAM ───
export PROJECT_ID=$PROJECT_ID
export PROJECT_NUMBER=$PROJECT_NUMBER
export REGION=$REGION
export ZONE=$ZONE
export ALUMNO=$ALUMNO
export COMPANERO=$COMPANERO
EOF
```

Habilita las APIs que vamos a usar:

```bash
gcloud services enable \
    iam.googleapis.com \
    cloudresourcemanager.googleapis.com \
    policytroubleshooter.googleapis.com \
    recommender.googleapis.com \
    bigquery.googleapis.com \
    compute.googleapis.com

# Output esperado (puede tardar 1-2 minutos):
# Operation "operations/acf.p2-..." finished successfully.
```

---

## Práctica 1 — Parte 1: Explorar la Jerarquía y la Allow Policy

### 1.1 ¿Dónde está mi proyecto en la jerarquía?

```bash
# Ancestros del proyecto (de abajo hacia arriba)
gcloud projects get-ancestors $PROJECT_ID

# Output esperado en una cuenta personal (sin organización):
# ID              TYPE
# mi-proyecto-123 project
#
# Output esperado en una cuenta de empresa:
# ID              TYPE
# mi-proyecto-123 project
# 123456789012    folder
# 987654321098    organization
```

**Pregunta:** si tu proyecto no tiene organización, ¿qué niveles de la jerarquía no puedes usar? ¿Qué consecuencias tiene para los custom roles y las Org Policies?

### 1.2 Leer la Allow Policy del Proyecto

```bash
gcloud projects get-iam-policy $PROJECT_ID --format=json > policy_inicial.json
cat policy_inicial.json
```

Fíjate en los tres campos que vimos en la slide *Anatomía de un Role Binding*:

```json
{
  "bindings": [
    {
      "members": [
        "user:tu-correo@gmail.com"
      ],
      "role": "roles/owner"
    },
    {
      "members": [
        "serviceAccount:123456789012-compute@developer.gserviceaccount.com"
      ],
      "role": "roles/editor"
    }
  ],
  "etag": "BwYd8Qk4pXs=",
  "version": 1
}
```

| Campo | Para qué sirve |
|-------|----------------|
| `bindings` | Lista de pares *principals + role* (+ condition) |
| `members` | Los **principals** (nombre histórico del campo) |
| `etag` | Control de concurrencia: si dos personas editan a la vez, la segunda escritura falla |
| `version` | `1` sin condiciones, **`3` obligatoria** si hay condiciones |

### 1.3 Ver los Principals en Formato Tabla

```bash
gcloud projects get-iam-policy $PROJECT_ID \
    --flatten="bindings[].members" \
    --format="table(bindings.role, bindings.members)"

# Output esperado:
# ROLE                                 MEMBERS
# roles/compute.serviceAgent           serviceAccount:service-123...@compute-system.iam.gserviceaccount.com
# roles/editor                         serviceAccount:123...-compute@developer.gserviceaccount.com
# roles/owner                          user:tu-correo@gmail.com
# ...
```

**Pregunta:** identifica en la salida un ejemplo de cada tipo de service account de las slides: **gestionada por el usuario**, **por defecto** y **service agent**. ¿Cuál de ellas tiene un *basic role*? ¿Por qué es un riesgo?

---

## Práctica 1 — Parte 2: Crear un Custom Role

### 2.1 Comparar Basic, Predefined y Custom

Antes de crear nada, mide cuántos permisos tiene cada tipo de rol:

```bash
# Basic role
gcloud iam roles describe roles/editor --format=json | jq '.includedPermissions | length'
# Output aproximado: varios miles (crece a medida que Google añade servicios)

# Predefined role
gcloud iam roles describe roles/storage.admin --format=json | jq '.includedPermissions | length'
# Output aproximado: 50-80

# Ver los permisos de un predefinido
gcloud iam roles describe roles/storage.admin \
    --format="value(includedPermissions)" | tr ';' '\n' | head -20
```

**Conclusión:** `roles/editor` tiene miles de permisos; `roles/storage.admin` tiene decenas. Nuestro custom role tendrá **cinco**.

### 2.2 Identificar los Permisos Necesarios

El analista debe **crear, ver, actualizar y borrar buckets**, pero **no tocar objetos**:

```bash
gcloud iam list-testable-permissions \
    //cloudresourcemanager.googleapis.com/projects/$PROJECT_ID \
    --filter="name:storage.buckets" \
    --format="table(name, stage, customRolesSupportLevel)"

# Output esperado (extracto):
# NAME                         STAGE  CUSTOM_ROLES_SUPPORT_LEVEL
# storage.buckets.create       GA     SUPPORTED
# storage.buckets.delete       GA     SUPPORTED
# storage.buckets.get          GA
# storage.buckets.list         GA
# storage.buckets.update       GA
# ...
```

> **Ojo:** algunos permisos aparecen con `customRolesSupportLevel: NOT_SUPPORTED` o `TESTING`. Esos no se pueden usar (o no conviene usarlos) en un custom role.

### 2.3 Definir el Rol en YAML

```bash
mkdir -p ~/iam-lab && cd ~/iam-lab

cat > custom-role.yaml <<'EOF'
title: "Administrador de Storage Limitado"
description: "Puede crear y eliminar buckets pero no leer ni escribir objetos ni modificar IAM"
stage: "ALPHA"
includedPermissions:
- storage.buckets.create
- storage.buckets.delete
- storage.buckets.get
- storage.buckets.list
EOF
```

Empezamos en `stage: ALPHA` para indicar que está en pruebas; al final de la parte lo pasaremos a `GA`.

### 2.4 Crear el Rol (a nivel de proyecto)

```bash
gcloud iam roles create storageAdminLimitado \
    --project=$PROJECT_ID \
    --file=custom-role.yaml

# Output esperado:
# Created role [storageAdminLimitado].
# description: Puede crear y eliminar buckets pero no leer ni escribir objetos ni modificar IAM
# etag: BwYd...
# includedPermissions:
# - storage.buckets.create
# - storage.buckets.delete
# - storage.buckets.get
# - storage.buckets.list
# name: projects/mi-proyecto-123/roles/storageAdminLimitado
# stage: ALPHA
# title: Administrador de Storage Limitado
```

> En empresa se crearía con `--organization=ORG_ID` para reutilizarlo en todos los proyectos. **Los custom roles no se pueden crear a nivel de carpeta.**

### 2.5 Actualizar el Rol

El analista también necesita cambiar la configuración de los buckets (por ejemplo, el versionado):

```bash
gcloud iam roles update storageAdminLimitado \
    --project=$PROJECT_ID \
    --add-permissions=storage.buckets.update \
    --stage=GA

# Verificar
gcloud iam roles describe storageAdminLimitado --project=$PROJECT_ID

# Listar los custom roles del proyecto
gcloud iam roles list --project=$PROJECT_ID
```

**Ciclo de vida de un custom role:**

| Acción | Comando | Efecto |
|--------|---------|--------|
| Desactivar | `gcloud iam roles update ... --stage=DISABLED` | Los bindings existentes dejan de conceder permisos |
| Borrar | `gcloud iam roles delete ...` | Se puede recuperar con `gcloud iam roles undelete` durante un periodo limitado |
| Reutilizar el ID | — | No hasta que termine el borrado (**44 días**) |
| Límite | — | 300 custom roles por organización y 300 por proyecto |

---

## Práctica 1 — Parte 3: Añadir un Usuario al Proyecto y Asignar el Rol

### 3.1 Conceder el Custom Role al Compañero

```bash
gcloud projects add-iam-policy-binding $PROJECT_ID \
    --member="user:$COMPANERO" \
    --role="projects/$PROJECT_ID/roles/storageAdminLimitado" \
    --condition=None

# Output esperado (extracto):
# Updated IAM policy for project [mi-proyecto-123].
# bindings:
# - members:
#   - user:companero@gmail.com
#   role: projects/mi-proyecto-123/roles/storageAdminLimitado
```

> El nombre del custom role incluye su ámbito: `projects/PROJECT_ID/roles/ID` (o `organizations/ORG_ID/roles/ID`). Los predefinidos empiezan por `roles/`.

### 3.2 Verificarlo en la Consola

1. Ve a **IAM & Admin → IAM**
2. Busca a tu compañero en la lista de *principals*
3. Comprueba que aparece el rol **Administrador de Storage Limitado**
4. Pulsa el lápiz y observa que el rol se puede editar o quitar desde aquí

### 3.3 Probar los Permisos (lo hace el compañero)

Tu compañero abre **su** Cloud Shell y trabaja contra **tu** proyecto:

```bash
# ─── En el Cloud Shell del COMPAÑERO ───
export PROYECTO_AJENO=mi-proyecto-123     # el PROJECT_ID de su compañero

# ✅ Debe funcionar: crear un bucket (nombre único global)
gcloud storage buckets create gs://$PROYECTO_AJENO-analista-$RANDOM \
    --project=$PROYECTO_AJENO \
    --location=us-central1

# ✅ Debe funcionar: listar buckets
gcloud storage buckets list --project=$PROYECTO_AJENO --format="value(name)"

# ❌ Debe fallar: subir un objeto
echo "hola" > prueba.txt
gcloud storage cp prueba.txt gs://NOMBRE_DEL_BUCKET_CREADO/

# Output esperado:
# ERROR: ... does not have storage.objects.create access to the Google Cloud Storage object.
# Permission 'storage.objects.create' denied on resource (or it may not exist).

# ❌ Debe fallar: listar VMs
gcloud compute instances list --project=$PROYECTO_AJENO

# Output esperado:
# ERROR: (gcloud.compute.instances.list) Some requests did not succeed:
#  - Required 'compute.instances.list' permission for 'projects/mi-proyecto-123'
```

Rellenad juntos esta tabla:

| Acción del compañero | Permiso necesario | ¿Resultado? |
|----------------------|-------------------|-------------|
| Crear bucket | `storage.buckets.create` | |
| Listar buckets | `storage.buckets.list` | |
| Subir objeto | `storage.objects.create` | |
| Listar VMs | `compute.instances.list` | |
| Ver la página IAM de la consola | `resourcemanager.projects.getIamPolicy` | |

> **Consola vs CLI:** es posible que la consola muestre avisos de "permisos insuficientes" en algunas páginas, porque la UI pide permisos extra (por ejemplo, `resourcemanager.projects.get`). La CLI solo pide los permisos exactos de cada operación.

---

## Práctica 1 — Parte 4: IAM Conditions y Policy Troubleshooter

### 4.1 Convertir el Acceso en Temporal

El analista solo debe tener acceso **hasta el final del curso**. Quitamos el binding permanente y lo sustituimos por uno **condicional**:

```bash
# Quitar el binding sin condición
gcloud projects remove-iam-policy-binding $PROJECT_ID \
    --member="user:$COMPANERO" \
    --role="projects/$PROJECT_ID/roles/storageAdminLimitado" \
    --all

# Añadirlo de nuevo con una condición de expiración
gcloud projects add-iam-policy-binding $PROJECT_ID \
    --member="user:$COMPANERO" \
    --role="projects/$PROJECT_ID/roles/storageAdminLimitado" \
    --condition='expression=request.time < timestamp("2027-06-30T23:59:59Z"),title=acceso-temporal-curso,description=Expira al final del curso 2026-2027'
```

### 4.2 Observar el Cambio a `version: 3`

```bash
gcloud projects get-iam-policy $PROJECT_ID --format=json \
    | jq '{version, etag, binding: (.bindings[] | select(.condition != null))}'

# Output esperado:
# {
#   "version": 3,
#   "etag": "BwYe...",
#   "binding": {
#     "condition": {
#       "description": "Expira al final del curso 2026-2027",
#       "expression": "request.time < timestamp(\"2027-06-30T23:59:59Z\")",
#       "title": "acceso-temporal-curso"
#     },
#     "members": ["user:companero@gmail.com"],
#     "role": "projects/mi-proyecto-123/roles/storageAdminLimitado"
#   }
# }
```

**Pregunta:** ¿por qué la policy ha pasado a `version: 3`? ¿Qué pasaría si una herramienta antigua leyera la policy en versión 1 y la volviera a escribir?

### 4.3 Reto: Condición por Nombre de Recurso

Sustituye la condición anterior por otra que solo permita trabajar con buckets cuyo nombre empiece por `analista-`:

```bash
# Pista: atributo resource.name y función startsWith()
# Los buckets se nombran como: projects/_/buckets/NOMBRE
--condition='expression=resource.name.startsWith("projects/_/buckets/analista-"),title=solo-buckets-analista'
```

Prueba qué ocurre cuando tu compañero intenta crear `gs://otro-nombre-$RANDOM`. Pensad juntos por qué `storage.buckets.list` deja de funcionar: ¿sobre qué recurso se evalúa ese permiso?

> Al terminar el reto, vuelve a dejar la condición de expiración del paso 4.1.

### 4.4 Diagnosticar con Policy Troubleshooter

```bash
gcloud policy-intelligence troubleshoot-policy iam \
    //cloudresourcemanager.googleapis.com/projects/$PROJECT_ID \
    --principal-email=$COMPANERO \
    --permission=storage.buckets.create

gcloud policy-intelligence troubleshoot-policy iam \
    //cloudresourcemanager.googleapis.com/projects/$PROJECT_ID \
    --principal-email=$COMPANERO \
    --permission=storage.objects.create
```

En la salida, busca `access: GRANTED` / `NOT_GRANTED` y qué **binding** concede (o no) el permiso. También puedes hacerlo en la consola: **IAM & Admin → Policy Troubleshooter**.

> **Novedad 2026:** cuando un usuario recibe un error de permisos, el mensaje incluye un *error ID* y, si tiene permisos, la consola le ofrece solicitar el acceso que le falta.

---

## Práctica 1 — Parte 5: Mínimo Privilegio en la Práctica (opcional)

### 5.1 IAM Recommender

IAM Recommender analiza los últimos 90 días de uso y propone sustituir roles demasiado amplios:

```bash
gcloud recommender recommendations list \
    --project=$PROJECT_ID \
    --location=global \
    --recommender=google.iam.policy.Recommender \
    --format="table(description, stateInfo.state, primaryImpact.category)"

# En un proyecto nuevo es normal que salga vacío: necesita historial de uso.
```

### 5.2 Roles Predefinidos por Función de Trabajo

```bash
# Roles pensados para perfiles (GA septiembre 2025)
for r in roles/iam.devOps roles/iam.mlEngineer roles/iam.dataScientist roles/iam.securityAuditor; do
  n=$(gcloud iam roles describe $r --format=json | jq '.includedPermissions | length')
  echo "$r → $n permisos"
done
```

**Pregunta:** ¿para qué casos usarías un rol por función y para cuáles un custom role?

### 5.3 Deny Policy (solo si tu proyecto pertenece a una organización)

Las deny policies necesitan el rol **Deny Admin** (`roles/iam.denyAdmin`) concedido **en la organización**. Con una cuenta personal no podrás ejecutarlo, pero analiza el ejemplo:

```bash
cat > deny-buckets-delete.json <<EOF
{
  "displayName": "Nadie salvo el equipo de plataforma puede borrar buckets",
  "rules": [
    {
      "denyRule": {
        "deniedPrincipals": ["principalSet://goog/public:all"],
        "exceptionPrincipals": ["principalSet://goog/group/plataforma@empresa.com"],
        "deniedPermissions": ["storage.googleapis.com/buckets.delete"]
      }
    }
  ]
}
EOF

gcloud iam policies create deny-buckets-delete \
    --attachment-point=cloudresourcemanager.googleapis.com/projects/$PROJECT_ID \
    --kind=denypolicies \
    --policy-file=deny-buckets-delete.json
```

**Preguntas:**
1. Aunque el compañero tenga `storage.buckets.delete` en su custom role, ¿podría borrar un bucket? ¿Por qué?
2. ¿En qué orden evalúa IAM una petición? (Pista: PAB → Deny → Allow)
3. Fíjate en el formato del permiso: `storage.googleapis.com/buckets.delete` (formato v2), no `storage.buckets.delete`.

---

## Práctica 2 — Parte 1: Crear una Service Account

### 1.1 Crear la Service Account

```bash
gcloud iam service-accounts create sa-bq-lector \
    --display-name="SA lectura BigQuery (Práctica 2)" \
    --description="Lee datos del dataset iam_lab. Sin claves."

export SA_EMAIL=sa-bq-lector@$PROJECT_ID.iam.gserviceaccount.com
echo "export SA_EMAIL=$SA_EMAIL" >> ~/.bashrc

gcloud iam service-accounts describe $SA_EMAIL
```

### 1.2 Los Tres Tipos de Service Account

```bash
gcloud iam service-accounts list \
    --format="table(email, displayName, disabled)"

# Output esperado:
# EMAIL                                                   DISPLAY NAME                         DISABLED
# sa-bq-lector@mi-proyecto-123.iam.gserviceaccount.com    SA lectura BigQuery (Práctica 2)     False
# 123456789012-compute@developer.gserviceaccount.com      Compute Engine default service account False
```

| Tipo | Ejemplo | ¿Quién la gestiona? |
|------|---------|---------------------|
| Gestionada por el usuario | `sa-bq-lector@PROJECT_ID.iam.gserviceaccount.com` | Tú |
| Por defecto | `PROJECT_NUMBER-compute@developer.gserviceaccount.com` | Tú (la crea el servicio) |
| Service agent | `service-PROJECT_NUMBER@compute-system.iam.gserviceaccount.com` | Google |

> Los service agents **no aparecen** en `service-accounts list`: viven en proyectos de Google. Los viste en la policy en la Práctica 1 (paso 1.3).

### 1.3 Comprobar que no Tiene Claves

```bash
gcloud iam service-accounts keys list \
    --iam-account=$SA_EMAIL \
    --managed-by=user

# Output esperado:
# Listed 0 items.
```

Esa es la situación ideal y la mantendremos durante todo el lab.

---

## Práctica 2 — Parte 2: Permisos Mínimos sobre BigQuery

### 2.1 Crear el Dataset y una Tabla de Trabajo

Lo haces tú, como Owner:

```bash
bq --location=US mk --dataset \
    --description="Dataset de la práctica de IAM" \
    $PROJECT_ID:iam_lab

bq query --use_legacy_sql=false '
CREATE TABLE iam_lab.nombres_top AS
SELECT name, SUM(number) AS total
FROM `bigquery-public-data.usa_names.usa_1910_current`
GROUP BY name
ORDER BY total DESC
LIMIT 100'

bq head -n 5 iam_lab.nombres_top
```

### 2.2 Diseñar los Permisos

La aplicación de informes necesita:

| Necesidad | Permiso | Rol predefinido mínimo | Ámbito |
|-----------|---------|------------------------|--------|
| Lanzar queries (y que se facturen al proyecto) | `bigquery.jobs.create` | `roles/bigquery.jobUser` | Proyecto |
| Leer tablas | `bigquery.tables.getData` | `roles/bigquery.dataViewer` | Proyecto (o dataset) |
| Crear o borrar tablas | — | **No se concede** | — |

### 2.3 Conceder Solo `jobUser` (de momento)

```bash
gcloud projects add-iam-policy-binding $PROJECT_ID \
    --member="serviceAccount:$SA_EMAIL" \
    --role="roles/bigquery.jobUser" \
    --condition=None
```

Concedemos `dataViewer` **más tarde**, para ver el error primero.

### 2.4 Permitir que Tú Impersones a la SA

Para actuar como la SA necesitas el rol **Service Account Token Creator** **sobre la propia SA** (no sobre el proyecto):

```bash
gcloud iam service-accounts add-iam-policy-binding $SA_EMAIL \
    --member="user:$ALUMNO" \
    --role="roles/iam.serviceAccountTokenCreator"

# Ver la allow policy de la SA (la SA también es un recurso)
gcloud iam service-accounts get-iam-policy $SA_EMAIL
```

> La propagación de cambios en IAM puede tardar unos minutos. Si en el paso siguiente sale `PERMISSION_DENIED ... iam.serviceAccounts.getAccessToken`, espera 1-2 minutos y repite.

### 2.5 Primera Prueba: Token de Corta Duración

```bash
gcloud auth print-access-token --impersonate-service-account=$SA_EMAIL

# Output esperado:
# WARNING: This command is using service account impersonation. All API calls will be executed as [sa-bq-lector@...].
# ya29.c.c0ASRK0Ga...   ← token de acceso, válido 1 hora
```

**Pregunta:** compara este token con una clave JSON. ¿Cuánto dura cada uno? ¿Qué pasa si alguien lo filtra?

---

## Práctica 2 — Parte 3: Acceso a BigQuery con SDK, ADC e Impersonación

### 3.1 Preparar el Entorno Python con uv

```bash
cd ~/iam-lab

# Instalar uv (si no está en Cloud Shell)
curl -LsSf https://astral.sh/uv/install.sh | sh
source $HOME/.local/bin/env

# Crear venv e instalar el SDK
uv venv
source .venv/bin/activate
uv pip install google-cloud-bigquery

# Verificar
python -c "import google.cloud.bigquery as bq; print('BigQuery SDK', bq.__version__)"
```

### 3.2 Configurar ADC con Impersonación

**Application Default Credentials (ADC)** es el mecanismo con el que las librerías de Google buscan credenciales automáticamente. Le decimos que use **tu identidad para impersonar a la SA**:

```bash
gcloud auth application-default login \
    --impersonate-service-account=$SA_EMAIL

# Sigue el enlace, autoriza con TU cuenta y pega el código.
# Output esperado:
# Credentials saved to file: [/tmp/.../application_default_credentials.json]
# These credentials will be used by any library that requests Application Default Credentials (ADC).

# Ver qué se ha guardado: NO es una clave de la SA, es tu credencial + a quién impersonar
# (en Cloud Shell el directorio de configuración de gcloud está en /tmp)
ADC_FILE="$(gcloud info --format='value(config.paths.global_config_dir)')/application_default_credentials.json"
jq '{type, service_account_impersonation_url}' "$ADC_FILE"

# Output esperado:
# {
#   "type": "impersonated_service_account",
#   "service_account_impersonation_url": "https://iamcredentials.googleapis.com/v1/projects/-/serviceAccounts/sa-bq-lector@...:generateAccessToken"
# }
```

### 3.3 Script de Consulta

```python
# Archivo: ~/iam-lab/consulta_bq.py
"""
Práctica 2 — Acceso a BigQuery con ADC.
El script NO contiene credenciales: las obtiene de ADC
(impersonación en Cloud Shell, metadata server en la VM).
"""
import os

import google.auth
import google.auth.transport.requests
from google.api_core.exceptions import Forbidden
from google.cloud import bigquery

PROJECT_ID = os.environ["PROJECT_ID"]

credentials, _ = google.auth.default()
credentials.refresh(google.auth.transport.requests.Request())   # obtiene el token y resuelve la identidad
identidad = getattr(credentials, "service_account_email", None) or getattr(
    credentials, "_target_principal", "desconocida"
)
print(f"🔐 Identidad ADC: {identidad}")
print(f"   Tipo de credencial: {type(credentials).__module__}.{type(credentials).__name__}\n")

client = bigquery.Client(project=PROJECT_ID, credentials=credentials)


def ejecutar(titulo: str, sql: str) -> None:
    print(f"── {titulo}")
    try:
        filas = client.query(sql).result()
        for fila in list(filas)[:5]:
            print("   ", dict(fila))
        print("   ✅ OK\n")
    except Forbidden as e:
        print(f"   ❌ 403 Forbidden: {e.message.splitlines()[0]}\n")


# 1. Dataset público (solo necesita bigquery.jobs.create en NUESTRO proyecto)
ejecutar(
    "Dataset público: palabras más usadas por Shakespeare",
    """
    SELECT word, SUM(word_count) AS total
    FROM `bigquery-public-data.samples.shakespeare`
    GROUP BY word ORDER BY total DESC LIMIT 5
    """,
)

# 2. Tabla propia (necesita bigquery.tables.getData → roles/bigquery.dataViewer)
ejecutar(
    "Tabla propia: iam_lab.nombres_top",
    f"SELECT name, total FROM `{PROJECT_ID}.iam_lab.nombres_top` ORDER BY total DESC LIMIT 5",
)

# 3. Escritura (NO debe estar permitida: mínimo privilegio)
ejecutar(
    "Escritura: crear una tabla nueva",
    f"CREATE TABLE `{PROJECT_ID}.iam_lab.prohibida` AS SELECT 1 AS x",
)
```

### 3.4 Ejecutar — Primera Vuelta (sin `dataViewer`)

```bash
python consulta_bq.py

# Output esperado:
# 🔐 Identidad ADC: sa-bq-lector@mi-proyecto-123.iam.gserviceaccount.com
#    Tipo de credencial: google.auth.impersonated_credentials.Credentials
#
# ── Dataset público: palabras más usadas por Shakespeare
#     {'word': 'the', 'total': 25568}
#     ...
#    ✅ OK
#
# ── Tabla propia: iam_lab.nombres_top
#    ❌ 403 Forbidden: Access Denied: Table mi-proyecto-123:iam_lab.nombres_top: User does not have permission to query table ...
#
# ── Escritura: crear una tabla nueva
#    ❌ 403 Forbidden: Access Denied: Dataset mi-proyecto-123:iam_lab: Permission bigquery.tables.create denied ...
```

### 3.5 Conceder `dataViewer` y Repetir

```bash
gcloud projects add-iam-policy-binding $PROJECT_ID \
    --member="serviceAccount:$SA_EMAIL" \
    --role="roles/bigquery.dataViewer" \
    --condition=None

# Esperar ~1 minuto y repetir
python consulta_bq.py

# Output esperado:
# ── Dataset público ...        ✅ OK
# ── Tabla propia ...           ✅ OK   ← ahora sí
# ── Escritura ...              ❌ 403  ← sigue prohibido (correcto)
```

### 3.6 Alternativa: Impersonación desde el Código

En lugar de configurar ADC, puedes impersonar dentro del programa. Útil cuando una aplicación tiene que actuar como varias SA:

```python
# Archivo: ~/iam-lab/consulta_impersonada.py
import os

import google.auth
from google.auth import impersonated_credentials
from google.cloud import bigquery

PROJECT_ID = os.environ["PROJECT_ID"]
SA_EMAIL = os.environ["SA_EMAIL"]

origen, _ = google.auth.default()            # tus credenciales (o las de quien ejecute)
destino = impersonated_credentials.Credentials(
    source_credentials=origen,
    target_principal=SA_EMAIL,
    target_scopes=["https://www.googleapis.com/auth/cloud-platform"],
    lifetime=600,                             # token válido 10 minutos
)

client = bigquery.Client(project=PROJECT_ID, credentials=destino)
for fila in client.query(f"SELECT COUNT(*) AS n FROM `{PROJECT_ID}.iam_lab.nombres_top`").result():
    print(f"Filas visibles como {SA_EMAIL}: {fila.n}")
```

```bash
# Volver a ADC con tu propia identidad para probar la impersonación desde código
gcloud auth application-default revoke --quiet
gcloud auth application-default login
python consulta_impersonada.py
```

### 3.7 Auditoría: ¿Quién Hizo Qué?

1. Ve a **Logging → Logs Explorer**
2. Ejecuta esta consulta:

```
protoPayload.authenticationInfo.principalEmail="sa-bq-lector@PROJECT_ID.iam.gserviceaccount.com"
protoPayload.serviceName="bigquery.googleapis.com"
```

3. Abre una entrada y busca `authenticationInfo.serviceAccountDelegationInfo`: aparece **tu usuario** como quien impersonó a la SA. Esta es la trazabilidad que no tendrías con una clave JSON compartida.

---

## Práctica 2 — Parte 4: Asignar la Service Account a una VM

### 4.1 Crear la VM con la SA Adjunta

```bash
gcloud compute instances create vm-sa-lab \
    --zone=$ZONE \
    --machine-type=e2-micro \
    --image-family=debian-12 \
    --image-project=debian-cloud \
    --service-account=$SA_EMAIL \
    --scopes=cloud-platform \
    --shielded-secure-boot

# Output esperado:
# Created [https://www.googleapis.com/compute/v1/projects/.../zones/us-central1-a/instances/vm-sa-lab].
# NAME       ZONE           MACHINE_TYPE  PREEMPTIBLE  INTERNAL_IP  EXTERNAL_IP    STATUS
# vm-sa-lab  us-central1-a  e2-micro                   10.128.0.2   34.x.x.x       RUNNING
```

> **Permiso necesario:** para adjuntar una SA a un recurso necesitas `iam.serviceAccounts.actAs` sobre ella (rol **Service Account User**). Como Owner ya lo tienes. Pregunta: ¿qué riesgo hay en dar `serviceAccountUser` a todo el mundo a nivel de proyecto?
>
> **`--scopes=cloud-platform`**: los *access scopes* son un mecanismo heredado. La práctica recomendada es dar el scope amplio y controlar el acceso **solo con IAM**.

### 4.2 Copiar el Script y Conectarse

```bash
gcloud compute scp ~/iam-lab/consulta_bq.py vm-sa-lab:~ --zone=$ZONE
gcloud compute ssh vm-sa-lab --zone=$ZONE
```

### 4.3 El Metadata Server

Dentro de la VM:

```bash
# ¿Con qué identidad corre la VM?
curl -s -H "Metadata-Flavor: Google" \
    http://metadata.google.internal/computeMetadata/v1/instance/service-accounts/default/email
# Output esperado: sa-bq-lector@mi-proyecto-123.iam.gserviceaccount.com

# Token de acceso de corta duración (lo que usan las librerías por debajo)
curl -s -H "Metadata-Flavor: Google" \
    http://metadata.google.internal/computeMetadata/v1/instance/service-accounts/default/token \
    | python3 -m json.tool
# Output esperado:
# {
#     "access_token": "ya29.c.c0ASRK0Ga...",
#     "expires_in": 3599,
#     "token_type": "Bearer"
# }

# gcloud también la usa automáticamente
gcloud auth list
```

### 4.4 Ejecutar el Mismo Script sin Credenciales

```bash
# ─── Dentro de la VM ───
curl -LsSf https://astral.sh/uv/install.sh | sh
source $HOME/.local/bin/env

uv venv && source .venv/bin/activate
uv pip install google-cloud-bigquery

export PROJECT_ID=$(curl -s -H "Metadata-Flavor: Google" \
    http://metadata.google.internal/computeMetadata/v1/project/project-id)

python consulta_bq.py

# Output esperado:
# 🔐 Identidad ADC: sa-bq-lector@mi-proyecto-123.iam.gserviceaccount.com
#    Tipo de credencial: google.auth.compute_engine.credentials.Credentials
# ── Dataset público ...  ✅ OK
# ── Tabla propia ...     ✅ OK
# ── Escritura ...        ❌ 403
```

**Mismo código, otra fuente de credenciales**: en Cloud Shell eran credenciales impersonadas; en la VM, el metadata server. Por eso el código nunca debe llevar credenciales.

### 4.5 Comprobar los Límites de la SA

```bash
# ─── Dentro de la VM ───
# ✅ BigQuery con la CLI
bq query --use_legacy_sql=false \
    "SELECT COUNT(*) AS n FROM \`$PROJECT_ID.iam_lab.nombres_top\`"

# ❌ Cloud Storage: la SA no tiene ningún permiso de storage
gcloud storage buckets list
# Output esperado:
# ERROR: (gcloud.storage.buckets.list) HTTPError 403: sa-bq-lector@... does not have storage.buckets.list access ...

# ❌ Compute: tampoco
gcloud compute instances list
```

```bash
exit   # salir de la VM
```

### 4.6 Reto: Cambiar la SA de una VM

La SA de una VM solo se puede cambiar con la VM **parada**:

```bash
gcloud compute instances stop vm-sa-lab --zone=$ZONE

gcloud compute instances set-service-account vm-sa-lab \
    --zone=$ZONE \
    --service-account=$PROJECT_NUMBER-compute@developer.gserviceaccount.com \
    --scopes=cloud-platform

gcloud compute instances start vm-sa-lab --zone=$ZONE
```

Vuelve a entrar por SSH y repite el paso 4.5. ¿Ahora puedes listar buckets? ¿Por qué? (Pista: mira qué rol tenía la SA por defecto en el paso 1.3 de la Práctica 1).

**Conclusión:** la SA por defecto con `roles/editor` es justo lo que el **security baseline** evita en las organizaciones nuevas.

---

## Práctica 2 — Parte 5: Claves JSON y Security Baseline

### 5.1 ¿Por Qué No Usamos Claves?

| Método | Duración de la credencial | Dónde vive | Recomendado |
|--------|---------------------------|------------|-------------|
| SA adjunta (metadata server) | 1 hora, se renueva sola | En ningún fichero | ✅ |
| Impersonación | 1 hora (configurable) | En ningún fichero | ✅ |
| Workload Identity Federation | Corta | En ningún fichero | ✅ |
| Agent Identity (agentes de IA) | Corta, X.509 | En ningún fichero | ✅ |
| **Clave JSON de SA** | **Hasta que alguien la borre** | Un fichero que se copia, se sube a Git… | ❌ |

### 5.2 Comprobar la Org Policy (si tu proyecto está en una organización)

Las organizaciones creadas desde el **3 de mayo de 2024** tienen activas, entre otras, estas constraints:

```bash
gcloud org-policies describe iam.managed.disableServiceAccountKeyCreation \
    --project=$PROJECT_ID --effective

gcloud org-policies describe iam.automaticIamGrantsForDefaultServiceAccounts \
    --project=$PROJECT_ID --effective

# En un proyecto sin organización la constraint no está aplicada:
# la creación de claves está permitida, pero NO la vamos a usar.
```

**Pregunta de reflexión:** un compañero te pide la clave JSON de `sa-bq-lector` para ejecutar el script en su portátil. ¿Qué alternativa le propones? (Pista: Parte 3.)

---

## Cleanup y Mejores Prácticas

### Cleanup de Recursos

```bash
# ─── Práctica 2 ───

# Borrar la VM (⚠ DESTRUYE el disco)
gcloud compute instances delete vm-sa-lab --zone=$ZONE --quiet

# Borrar el dataset y sus tablas (⚠ ELIMINA DATOS)
bq rm -r -f -d $PROJECT_ID:iam_lab

# Quitar los roles de la SA en el proyecto
for r in roles/bigquery.jobUser roles/bigquery.dataViewer; do
  gcloud projects remove-iam-policy-binding $PROJECT_ID \
      --member="serviceAccount:$SA_EMAIL" --role=$r --all --quiet
done

# Borrar la SA
gcloud iam service-accounts delete $SA_EMAIL --quiet

# Volver ADC a tu identidad
gcloud auth application-default revoke --quiet

# ─── Práctica 1 ───

# Quitar el binding del compañero
gcloud projects remove-iam-policy-binding $PROJECT_ID \
    --member="user:$COMPANERO" \
    --role="projects/$PROJECT_ID/roles/storageAdminLimitado" \
    --all --quiet

# Borrar los buckets que creó el compañero (revisa los nombres antes)
gcloud storage buckets list --format="value(name)"
# gcloud storage rm --recursive gs://NOMBRE_BUCKET

# Borrar el custom role (recuperable durante un tiempo con 'gcloud iam roles undelete')
gcloud iam roles delete storageAdminLimitado --project=$PROJECT_ID --quiet

# ─── Verificación final ───
gcloud projects get-iam-policy $PROJECT_ID \
    --flatten="bindings[].members" \
    --format="table(bindings.role, bindings.members)"
```

### Comandos IAM Útiles

```bash
# Ver la policy completa
gcloud projects get-iam-policy $PROJECT_ID --format=json

# Ver los roles de un principal concreto
gcloud projects get-iam-policy $PROJECT_ID \
    --flatten="bindings[].members" \
    --filter="bindings.members:$COMPANERO" \
    --format="value(bindings.role)"

# Buscar roles predefinidos por palabra clave
gcloud iam roles list --filter="name:bigquery" --format="table(name, title)"

# Permisos de un rol
gcloud iam roles describe roles/bigquery.jobUser

# Policy de una service account (quién puede usarla o impersonarla)
gcloud iam service-accounts get-iam-policy $SA_EMAIL

# Diagnosticar un acceso
gcloud policy-intelligence troubleshoot-policy iam RECURSO \
    --principal-email=EMAIL --permission=PERMISO
```

### Mejores Prácticas Aplicadas

**1. Roles**
- ✅ Custom role con 5 permisos en lugar de `roles/storage.admin` o `roles/editor`
- ✅ `stage` para marcar el ciclo de vida del rol (ALPHA → GA)
- ✅ Roles predefinidos (`jobUser`, `dataViewer`) cuando cubren el caso exacto

**2. Bindings**
- ✅ Acceso temporal con IAM Conditions (`request.time`)
- ✅ Policy version 3 y `etag` en cuanto hay condiciones
- ✅ En empresa: conceder a **grupos**, no a usuarios individuales

**3. Service Accounts**
- ✅ Una SA por aplicación, con nombre y descripción claros
- ✅ Cero claves JSON: impersonación en desarrollo, SA adjunta en producción
- ✅ `serviceAccountTokenCreator` concedido **sobre la SA**, no sobre el proyecto
- ✅ Evitar la SA por defecto de Compute Engine (tiene `roles/editor` en proyectos antiguos)

**4. Verificación**
- ✅ Probar lo que **no** se debe poder hacer (403 esperados)
- ✅ Policy Troubleshooter para explicar un acceso
- ✅ Logs de auditoría con `serviceAccountDelegationInfo`

### Preguntas de Repaso

1. ¿Por qué no se puede crear un custom role a nivel de carpeta? ¿Qué harías si necesitas el mismo rol en 20 proyectos?
2. Tu compañero tiene `storage.buckets.delete` por herencia desde una carpeta. ¿Puedes quitárselo con una allow policy en el proyecto? ¿Y con una deny policy?
3. ¿Qué diferencia hay entre `roles/iam.serviceAccountUser` y `roles/iam.serviceAccountTokenCreator`?
4. En la Parte 4 el mismo script funcionó en Cloud Shell y en la VM. ¿De dónde sacó las credenciales en cada caso?
5. ¿Qué identidad usarías para un agente de IA desplegado en Agent Runtime? ¿Por qué no una SA con clave?


---

## Conclusión

Has trabajado con IAM de punta a punta sobre tu propio proyecto:

✅ **Allow policy**: leída, modificada y entendida (`bindings`, `etag`, `version`)
✅ **Custom role**: creado, actualizado y promocionado de ALPHA a GA
✅ **Usuario externo**: añadido con el mínimo privilegio y probado en pareja
✅ **IAM Conditions**: acceso temporal con policy version 3
✅ **Policy Troubleshooter**: diagnóstico de accesos concedidos y denegados
✅ **Service account dedicada**: permisos mínimos sobre BigQuery
✅ **ADC + impersonación**: acceso desde el SDK sin claves y con trazabilidad
✅ **SA adjunta a una VM**: credenciales automáticas vía metadata server
✅ **Security baseline**: por qué las claves JSON quedan como último recurso


