# 🎓 Despliegue de Moodle en AWS con CloudFormation

Laboratorio práctico para desplegar una plataforma Moodle completa en AWS utilizando **Infrastructure as Code** con CloudFormation. Todo el proceso está automatizado: solo necesitas ejecutar el template y configurar Moodle desde el navegador.

---

## 📐 Arquitectura

```
Internet
    │
    ▼
Internet Gateway (MoodleGateway)
    │
    ▼
┌─────────────────────────────────────────┐
│              VPC  10.0.0.0/16           │
│                                         │
│  ┌──────────────────────────────────┐   │
│  │  Subred Pública  10.0.1.0/24     │   │
│  │  (us-west-2a)                    │   │
│  │                                  │   │
│  │  ┌────────────────────────────┐  │   │
│  │  │  EC2 t2.micro (Ubuntu)     │  │   │
│  │  │  - Apache 2                │  │   │
│  │  │  - PHP 8.4                 │  │   │
│  │  │  - Moodle 5.0.6            │  │   │
│  │  │  SG: 22, 80, 443           │  │   │
│  │  └────────────────────────────┘  │   │
│  └──────────────────────────────────┘   │
│                                         │
│  ┌──────────────────────────────────┐   │
│  │  Subred Privada  10.0.2.0/24     │   │
│  │  (us-west-2b)                    │   │
│  │                                  │   │
│  │  ┌────────────────────────────┐  │   │
│  │  │  RDS MySQL 8.4             │  │   │
│  │  │  db.t4g.micro - 20 GiB     │  │   │
│  │  │  SG: 3306 solo desde EC2   │  │   │
│  │  └────────────────────────────┘  │   │
│  └──────────────────────────────────┘   │
└─────────────────────────────────────────┘
```

### Componentes desplegados

| Recurso | Tipo | Descripción |
|---|---|---|
| VPC | `AWS::EC2::VPC` | Red privada virtual `10.0.0.0/16` |
| Subred Pública | `AWS::EC2::Subnet` | `10.0.1.0/24` — EC2 con acceso a Internet |
| Subred Privada | `AWS::EC2::Subnet` | `10.0.2.0/24` — RDS sin acceso público |
| Internet Gateway | `AWS::EC2::InternetGateway` | Punto de salida a Internet |
| Tabla de Rutas | `AWS::EC2::RouteTable` | Enruta tráfico de la subred pública al IGW |
| SG EC2 | `AWS::EC2::SecurityGroup` | Abre puertos 22, 80, 443 |
| SG RDS | `AWS::EC2::SecurityGroup` | Abre puerto 3306 solo desde el SG de EC2 |
| Key Pair | `AWS::EC2::KeyPair` | Clave RSA PEM para acceso SSH |
| EC2 | `AWS::EC2::Instance` | Ubuntu 22.04, t2.micro |
| RDS | `AWS::RDS::DBInstance` | MySQL 8.4, db.t4g.micro |

---

## 🚀 Despliegue rápido

### Requisitos previos

- Cuenta de AWS activa
- Permisos para crear EC2, RDS, VPC, IAM (Key Pair)
- AWS CLI instalado (opcional, también se puede usar la consola)

### Opción A — Consola de AWS

1. Ve a **CloudFormation → Create stack → Upload a template file**
2. Sube el archivo `cloudformation/moodle-stack.yaml`
3. Introduce los parámetros:
   - `KeyPairName`: nombre para la clave SSH (ej. `MoodleKeyPair`)
   - `DBAdminPassword`: contraseña del usuario master de RDS
   - `DBMoodlePassword`: contraseña que usará Moodle para conectarse
4. Haz clic en **Create stack** y espera ~10 minutos

### Opción B — AWS CLI

```bash
aws cloudformation create-stack \
  --stack-name moodle-lab \
  --template-body file://cloudformation/moodle-stack.yaml \
  --parameters \
    ParameterKey=KeyPairName,ParameterValue=MoodleKeyPair \
    ParameterKey=DBAdminPassword,ParameterValue=TuPasswordSegura \
    ParameterKey=DBMoodlePassword,ParameterValue=TuPasswordMoodle \
  --region us-west-2
```

### Outputs del stack

Una vez completado el despliegue, CloudFormation muestra estos valores en la pestaña **Outputs**:

| Output | Descripción |
|---|---|
| `URLMoodle` | URL directa para abrir el instalador de Moodle |
| `IPPublicaEC2` | IP pública de la instancia EC2 |
| `EndpointRDS` | Endpoint del servidor de base de datos |
| `PuertoRDS` | Puerto MySQL (3306) |
| `SSMClavePrivada` | Ruta en AWS SSM donde se guarda la clave PEM |

---

## 🌐 Configuración desde el navegador

Tras el despliegue, abre la URL del Output `URLMoodle` y sigue estos pasos:

1. **Idioma** → Selecciona Español
2. **Rutas** → Confirma sin cambiar nada (ya están configuradas)
3. **Driver de BD** → Selecciona `mysqli`
4. **Conexión a BD** → Rellena con:
   - Servidor: valor del Output `EndpointRDS`
   - Base de datos: `dbmoodle`
   - Usuario: `adminmoodle`
   - Contraseña: valor de `DBAdminPassword`
   - Puerto: `3306`
5. **Licencia** → Acepta y continúa
6. **Administrador** → Crea tu usuario admin de Moodle
7. **Nombre del sitio** → Configura el nombre de tu plataforma

---

## 📁 Estructura del repositorio

```
moodle-aws-lab/
├── README.md                        # Este archivo
├── cloudformation/
│   └── moodle-stack.yaml            # Template CloudFormation completo
└── docs/
    ├── 01-guia-despliegue.md        # Guía paso a paso detallada
    └── 02-errores-y-fixes.md        # Errores encontrados y cómo se resolvieron
```

---

## ⚠️ Consideraciones de seguridad

- El puerto SSH (22) está abierto a `0.0.0.0/0`. En producción, restringe la IP de origen.
- Las contraseñas tienen valores por defecto en el template — **cámbialas antes de desplegar**.
- RDS no es públicamente accesible (`PubliclyAccessible: false`).
- Para entornos de producción, considera activar `MultiAZ: true` en RDS y usar HTTPS con un certificado SSL.

---

## 🛠️ Versiones utilizadas

| Componente | Versión |
|---|---|
| Moodle | 5.0.6 |
| PHP | 8.4 |
| MySQL (RDS) | 8.4.3 |
| Ubuntu | 22.04 LTS |
| EC2 | t2.micro |
| RDS | db.t4g.micro |
