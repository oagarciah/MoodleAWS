# 📋 Guía paso a paso — Despliegue de Moodle en AWS

Esta guía explica en detalle cada decisión tomada en el template de CloudFormation y cómo funciona cada componente.

---

## ¿Qué es CloudFormation?

**AWS CloudFormation** es un servicio que permite describir toda la infraestructura de AWS en un archivo de texto (YAML o JSON) y desplegarla automáticamente. En lugar de crear cada recurso a mano desde la consola, defines todo en un template y CloudFormation lo crea en el orden correcto.

Ventajas principales:
- **Reproducible**: el mismo template genera exactamente la misma infraestructura
- **Versionable**: puedes guardar el template en Git y ver la evolución
- **Eliminable**: borrar el stack elimina todos los recursos de golpe

---

## Paso 1 — La VPC

### ¿Qué es una VPC?

Una **VPC (Virtual Private Cloud)** es tu red privada dentro de AWS. Funciona como si tuvieras tu propio router y switch dedicado: tú controlas qué recursos pueden comunicarse entre sí y cuáles tienen acceso a Internet.

### Lo que crea el template

```yaml
MoodleVPC:
  Type: AWS::EC2::VPC
  Properties:
    CidrBlock: 10.0.0.0/16
    EnableDnsHostnames: true
    EnableDnsSupport: true
```

- **`CidrBlock: 10.0.0.0/16`**: rango de IPs privadas disponibles. El `/16` significa que tienes 65.536 direcciones IP disponibles (de `10.0.0.0` a `10.0.255.255`).
- **`EnableDnsHostnames` y `EnableDnsSupport`**: permiten que los recursos dentro de la VPC se comuniquen usando nombres de dominio en lugar de IPs. Necesario para que EC2 pueda resolver el endpoint de RDS.

---

## Paso 2 — Las subredes

### ¿Qué es una subred?

Una **subred** es una división dentro de la VPC. Sirve para separar recursos según su nivel de exposición a Internet:

- **Subred pública**: los recursos tienen IP pública y pueden salir/recibir tráfico de Internet.
- **Subred privada**: los recursos NO tienen IP pública. Solo se comunican dentro de la VPC.

### Lo que crea el template

```yaml
SubnetPublica:             # Para la instancia EC2
  CidrBlock: 10.0.1.0/24  # 256 IPs disponibles
  AvailabilityZone: us-west-2a
  MapPublicIpOnLaunch: true   # Asigna IP pública automáticamente

SubnetPrivada:             # Para la base de datos RDS
  CidrBlock: 10.0.2.0/24
  AvailabilityZone: us-west-2b
  MapPublicIpOnLaunch: false  # Sin IP pública
```

> **¿Por qué dos zonas de disponibilidad distintas?** RDS requiere un `DBSubnetGroup` con subredes en al menos dos zonas de disponibilidad diferentes, aunque solo use una.

---

## Paso 3 — Internet Gateway y tabla de rutas

### ¿Qué es un Internet Gateway?

El **Internet Gateway** es la puerta de enlace que conecta tu VPC con Internet. Sin él, ningún recurso de la VPC puede salir a Internet ni ser alcanzado desde fuera.

### ¿Qué es una tabla de rutas?

Una **tabla de rutas** es como un GPS para el tráfico de red: define hacia dónde va cada paquete según su destino.

### Lo que crea el template

```yaml
# 1. Crea el gateway
MoodleGateway:
  Type: AWS::EC2::InternetGateway

# 2. Lo conecta a la VPC
MoodleGatewayAttachment:
  Type: AWS::EC2::VPCGatewayAttachment

# 3. Crea la tabla de rutas
TablaRutasPublica:
  Type: AWS::EC2::RouteTable

# 4. Añade la ruta: "todo el tráfico (0.0.0.0/0) va al gateway"
RutaInternet:
  DestinationCidrBlock: 0.0.0.0/0
  GatewayId: !Ref MoodleGateway

# 5. Asocia la tabla de rutas con la subred pública
AsociacionSubnetPublica:
  Type: AWS::EC2::SubnetRouteTableAssociation
```

La subred privada **no tiene** esta asociación, por lo que su tráfico usa la tabla de rutas por defecto de la VPC, que no tiene ruta a Internet.

---

## Paso 4 — Security Groups

### ¿Qué es un Security Group?

Un **Security Group** actúa como un firewall virtual para cada recurso. Define qué tráfico puede entrar (reglas de entrada o *ingress*) y cuál puede salir (reglas de salida o *egress*).

### Security Group de EC2

```yaml
SGMoodleEC2:
  SecurityGroupIngress:
    - Puerto 22   # SSH — para conectarte a la instancia
    - Puerto 80   # HTTP — para Moodle en el navegador
    - Puerto 443  # HTTPS — para Moodle con SSL
```

### Security Group de RDS

```yaml
SGMoodleRDS:
  SecurityGroupIngress:
    - Puerto 3306  # MySQL
      SourceSecurityGroupId: !Ref SGMoodleEC2  # Solo desde EC2
```

> La clave aquí es `SourceSecurityGroupId`: en lugar de permitir una IP concreta, se permite tráfico de cualquier recurso que tenga el Security Group de EC2 asignado. Esto es más seguro y flexible.

---

## Paso 5 — Key Pair

### ¿Qué es un Key Pair?

Un **Key Pair** es un par de claves criptográficas (pública + privada) que permite conectarte a la instancia EC2 por SSH de forma segura, sin contraseña.

- AWS guarda la **clave pública** en la instancia.
- Tú descargas la **clave privada** (`.pem`) para usarla desde tu equipo.

### Dónde encontrar la clave privada

CloudFormation guarda automáticamente la clave privada en **AWS Systems Manager Parameter Store**. El Output `SSMClavePrivada` del stack te indica la ruta exacta.

Para descargarla:

```bash
aws ssm get-parameter \
  --name "/ec2/keypair/<KeyPairId>" \
  --with-decryption \
  --query "Parameter.Value" \
  --output text > MoodleKeyPair.pem

chmod 400 MoodleKeyPair.pem
```

Para conectarte por SSH:

```bash
ssh -i MoodleKeyPair.pem ubuntu@<IP_PUBLICA_EC2>
```

---

## Paso 6 — RDS MySQL

### ¿Qué es RDS?

**Amazon RDS (Relational Database Service)** es un servicio de base de datos gestionado. AWS se encarga de los backups, parches de seguridad, y la disponibilidad. Tú solo gestionas los datos.

### Lo que crea el template

```yaml
MoodleRDS:
  Engine: mysql
  EngineVersion: 8.4.3
  DBInstanceClass: db.t4g.micro   # La instancia más pequeña (capa gratuita)
  MasterUsername: adminmoodle
  MasterUserPassword: !Ref DBAdminPassword
  DBName: dbmoodle                # Crea esta BD automáticamente
  AllocatedStorage: 20            # 20 GiB de almacenamiento
  PubliclyAccessible: false       # Sin acceso desde Internet
  MultiAZ: false                  # Una sola zona (laboratorio)
```

> **`DBName: dbmoodle`**: RDS crea automáticamente esta base de datos al arrancar. Esto elimina la necesidad de ejecutar `CREATE DATABASE` manualmente.

---

## Paso 7 — EC2 e instalación automática

### UserData: el script de arranque

El bloque **UserData** es un script bash que se ejecuta automáticamente la primera vez que arranca la instancia. Instala y configura todo sin intervención manual.

### Qué hace el script

```
1. Configura logs en /var/log/userdata.log
2. Instala dependencias base (wget, curl, mysql-client...)
3. Añade el repositorio PPA de PHP
4. Instala PHP 8.4 y todas las extensiones necesarias para Moodle
5. Instala Apache y activa los módulos rewrite, ssl y headers
6. Descarga Moodle 5.0.6 y lo descomprime en /var/www/html/moodle
7. Crea /var/moodledata y configura permisos
8. Ajusta max_input_vars=5000 en php.ini
9. Ejecuta GRANT ALL PRIVILEGES en RDS
```

### Comprobar que el script terminó correctamente

```bash
cat /var/log/userdata.log
```

Si la última línea es `=== UserData completado <fecha> ===`, todo fue bien.

---

## Paso 8 — Configurar Moodle desde el navegador

Una vez el stack esté en estado `CREATE_COMPLETE` (puede tardar 10-15 minutos), abre la URL del Output `URLMoodle` y sigue el instalador:

### Pantalla 1 — Idioma
Selecciona **Español**.

### Pantalla 2 — Rutas
Confirma sin cambiar nada. Las rutas ya están configuradas:
- Directorio Moodle: `/var/www/html/moodle`
- Directorio de datos: `/var/moodledata`

### Pantalla 3 — Driver de base de datos
Selecciona **mysqli** (driver nativo de MySQL para PHP).

### Pantalla 4 — Conexión a la base de datos

| Campo | Valor |
|---|---|
| Servidor de base de datos | Output `EndpointRDS` del stack |
| Nombre de base de datos | `dbmoodle` |
| Usuario | `adminmoodle` |
| Contraseña | valor de `DBAdminPassword` |
| Puerto | `3306` |

### Pantalla 5 — Licencia
Acepta la licencia GPL de Moodle.

### Pantalla 6 — Instalación
Moodle crea todas las tablas en la base de datos. Puede tardar varios minutos.

### Pantalla 7 — Cuenta administrador
Crea el usuario administrador de Moodle (distinto al usuario de AWS).

### Pantalla 8 — Nombre del sitio
Configura el nombre y descripción de tu plataforma.

¡Listo! Ya tienes Moodle funcionando.
