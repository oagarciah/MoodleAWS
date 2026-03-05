# 🐛 Errores encontrados y cómo se resolvieron

Durante el desarrollo de este laboratorio se encontraron varios errores. Este documento los recoge con su causa y solución, para que sirvan de referencia.

---

## Error 1 — `required key [KeyName] not found`

### Mensaje completo
```
Properties validation failed for resource PK1KeyPair with message:
#: required key [KeyName] not found
```

### Causa
El recurso `AWS::EC2::KeyPair` requiere la propiedad `KeyName` para asignar un nombre al Key Pair. Sin ella, CloudFormation no sabe cómo llamarlo.

### Solución incorrecta (primer intento)
Se añadió `KeyName` con un valor estático:
```yaml
PK1KeyPair:
  Type: AWS::EC2::KeyPair
  Properties:
    KeyName: MoodleKeyPair   # Falla — ver Error 2
```

### Solución correcta
`KeyName` debe ser un string literal directo. No acepta referencias dinámicas (`!Ref`, `!Sub`):
```yaml
MoodleKeyPair:
  Type: AWS::EC2::KeyPair
  Properties:
    KeyName: MoodleKeyPair   # String literal — funciona
    KeyFormat: pem
    KeyType: rsa
```

---

## Error 2 — `Requested attribute KeyName must be a readonly property`

### Mensaje completo
```
Requested attribute KeyName must be a readonly property in schema for AWS::EC2::KeyPair.
Rollback requested by user.
```

### Causa
El schema de CloudFormation para `AWS::EC2::KeyPair` considera `KeyName` como atributo de solo lectura cuando se pasa mediante una referencia dinámica (`!Ref` a un parámetro). CloudFormation lo interpreta como que intentas modificar un atributo que ya fue asignado.

### Comportamiento contradictorio

Este error es confuso porque:

| Configuración | Resultado |
|---|---|
| Sin `KeyName` | ❌ *required key not found* |
| `KeyName: !Ref Parametro` | ❌ *readonly property* |
| `KeyName: MoodleKeyPair` (string literal) | ✅ Funciona |

### Solución
Usar un **string literal** directamente en el YAML, no una referencia:
```yaml
KeyName: MoodleKeyPair   # Correcto
KeyName: !Ref KeyPairName  # Incorrecto
```

---

## Error 3 — El UserData no ejecutaba PHP ni Apache

### Síntoma
MySQL se instalaba pero el script se detenía antes de instalar PHP, Apache y Moodle.

### Causas encontradas (había 4 simultáneas)

**Causa A — `sudo mysql_secure_installation` bloqueaba el script**

Este comando es interactivo: espera que el usuario responda preguntas por teclado. En el contexto de UserData no hay teclado, por lo que el script se quedaba bloqueado indefinidamente.

```bash
# Incorrecto — espera input del usuario
sudo mysql_secure_installation

# Solución — eliminarlo (no es necesario para RDS)
```

**Causa B — `sudo su` atrapaba el resto del script**

`sudo su` abre un nuevo shell interactivo. Todo lo que sigue en el script queda dentro de ese subshell y nunca se ejecuta en el contexto del UserData.

```bash
# Incorrecto — abre un subshell y el script no continúa
sudo su
apt install php8.4   # Nunca se ejecuta

# Solución — eliminar sudo su (UserData ya corre como root)
apt install php8.4
```

**Causa C — El heredoc `<<EOF` con indentación no cerraba**

Bash solo reconoce el delimitador `EOF` si está en la columna 0 (sin espacios ni tabuladores delante). Con indentación, bash nunca encuentra el cierre del heredoc.

```bash
# Incorrecto — EOF con indentación no cierra el heredoc
mysql ... <<EOF
          CREATE DATABASE ...;
          EOF     # bash no lo reconoce como cierre

# Solución — EOF en columna 0
mysql ... <<EOF
CREATE DATABASE ...;
EOF
```

**Causa D — Espacio entre `-p` y la contraseña en MySQL**

MySQL interpreta `-p password` (con espacio) como que `-p` no tiene contraseña y `password` es el nombre de la base de datos.

```bash
# Incorrecto — MySQL interpreta 'mipassword' como nombre de BD
mysql -u admin -p mipassword

# Correcto — sin espacio entre -p y la contraseña
mysql -u admin -pmipassword
```

---

## Error 4 — `No such file or directory: /var/log/userdata.log`

### Síntoma
El archivo de log no existía en la instancia.

### Causa
El script usaba `exec > >(tee /var/log/userdata.log | logger -t userdata) 2>&1`, que utiliza **process substitution** (`>(...)`) de bash. Esta característica requiere un terminal interactivo y no funciona en el contexto de UserData.

```bash
# Incorrecto — process substitution no funciona en UserData
exec > >(tee /var/log/userdata.log | logger -t userdata) 2>&1

# Correcto — redirección simple
LOG=/var/log/userdata.log
touch $LOG && chmod 644 $LOG
exec > $LOG 2>&1
```

> **Tip**: Si el UserData falla antes de crear el log, siempre puedes ver la salida en `/var/log/cloud-init-output.log`, que AWS crea automáticamente.

---

## Error 5 — `bad substitution: ${MoodleRDSInstance.Endpoint.Address}`

### Mensaje completo
```
line 14: ${MoodleRDSInstance.Endpoint.Address}: bad substitution
```

### Causa
Dentro de un bloque `!Sub` de CloudFormation, la sintaxis `${...}` es compartida entre CloudFormation y bash. Al asignar el endpoint a una variable bash:

```bash
RDS_HOST="${MoodleRDSInstance.Endpoint.Address}"
```

CloudFormation resuelve `${MoodleRDSInstance.Endpoint.Address}` correctamente y lo sustituye por el valor real del endpoint. Pero al usar esa variable en bash con `$${RDS_HOST}`, CloudFormation la pasa como `${RDS_HOST}` al script, y bash falla porque no encuentra esa variable definida en ese punto de la ejecución.

### Regla general dentro de `!Sub`

| Sintaxis | Lo interpreta | Resultado |
|---|---|---|
| `${RecursoCloudFormation}` | CloudFormation | ✅ Resuelve el valor del recurso |
| `$${VariableBash}` | CloudFormation → bash | ✅ Queda como `${VariableBash}` para bash |
| `${VariableBash}` | CloudFormation | ❌ CFN intenta resolverlo como recurso |

### Solución
Inyectar el endpoint directamente en la llamada sin pasar por variable bash:

```bash
# Incorrecto — variable intermedia que confunde a !Sub
RDS_HOST="${MoodleRDSInstance.Endpoint.Address}"
mysql -h "$${RDS_HOST}" ...

# Correcto — referencia directa en la llamada
mysql -h "${MoodleRDSInstance.Endpoint.Address}" ...
```

---

## Error 6 — `Unresolved resource dependencies [RDS_HOST, RDS_PORT]`

### Mensaje completo
```
Template format error: Unresolved resource dependencies [RDS_HOST, RDS_PORT]
in the Resources block of the template
```

### Causa
CloudFormation validaba el template antes del despliegue y encontraba `${RDS_HOST}` y `${RDS_PORT}` dentro del bloque `!Sub`. Como no existen recursos en el template con esos nombres, lanzaba el error.

Esto ocurrió al intentar usar variables bash como paso intermedio dentro de `!Sub`.

### Solución
La misma que el Error 5: usar las referencias de CloudFormation directamente, sin variables intermedias:

```bash
mysql -h "${MoodleRDS.Endpoint.Address}" -P "${MoodleRDS.Endpoint.Port}" ...
```

---

## Error 7 — `can not read a block mapping entry` (YAML inválido)

### Mensaje completo
```
can not read a block mapping entry; a multiline key may not be an implicit key (264:11)
```

### Causa
El heredoc `<<EOF` con su contenido en columna 0 dentro del bloque `!Sub` confundía al parser YAML. Las líneas `GRANT ALL PRIVILEGES ON dbmoodle.*` y `FLUSH PRIVILEGES;` en columna 0 parecían claves de un mapping YAML.

```yaml
# El parser YAML interpreta estas líneas como claves de mapping
UserData:
  Fn::Base64: !Sub |
    mysql ... <<EOF
GRANT ALL PRIVILEGES ON dbmoodle.* TO 'adminmoodle'@'%';   # ← YAML cree que es clave
FLUSH PRIVILEGES;                                            # ← YAML cree que es clave
EOF
```

### Solución
Reemplazar el heredoc por la opción `-e` de MySQL, que permite pasar comandos SQL directamente en la misma línea:

```bash
# Solución — todo en una línea, sin heredoc
mysql -h "..." -u adminmoodle -pPasswd \
  -e "GRANT ALL PRIVILEGES ON dbmoodle.* TO 'adminmoodle'@'%'; FLUSH PRIVILEGES;"
```

---

## Error 8 — `Access denied for user 'adminmoodle'`

### Mensaje completo
```
Warning: mysqli::__construct(): (HY000/1045): Access denied for user
'adminmoodle'@'10.0.1.133' (using password: YES)
```

### Causa
En el instalador de Moodle se estaban introduciendo credenciales incorrectas para la base de datos. La contraseña introducida no coincidía con el valor del parámetro `DBAdminPassword` usado en el despliegue.

### Diagnóstico
Para verificar que el usuario tiene los permisos correctos, conéctate por SSH a EC2 y ejecuta:

```bash
mysql -h <ENDPOINT_RDS> -u adminmoodle -p<DBAdminPassword> \
  -e "SHOW GRANTS FOR 'adminmoodle'@'%';"
```

Si devuelve `GRANT ALL PRIVILEGES ON dbmoodle.*`, los permisos son correctos y el problema es de credenciales en el formulario de Moodle.

### Solución
En la pantalla de configuración de base de datos del instalador de Moodle, usar exactamente:
- **Usuario**: `adminmoodle`
- **Contraseña**: el valor exacto introducido en el parámetro `DBAdminPassword` durante el despliegue del stack

---

## Lecciones aprendidas

1. **`!Sub` y bash comparten `${}`**: dentro de UserData con `!Sub`, las variables bash deben escribirse como `$${VARIABLE}` para que CloudFormation no las interprete como recursos.

2. **CloudFormation valida antes de desplegar**: errores de referencias inexistentes se detectan antes de crear ningún recurso.

3. **El heredoc y YAML no se llevan bien**: evitar heredocs dentro de bloques `!Sub`. Usar `-e` para comandos SQL o `printf` para texto multilínea.

4. **UserData ya corre como root**: `sudo` y `sudo su` son innecesarios y problemáticos en scripts de UserData.

5. **`/var/log/cloud-init-output.log` siempre existe**: es el fallback cuando el log personalizado no se crea.
