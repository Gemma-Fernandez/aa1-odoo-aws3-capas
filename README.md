# AA1 - Odoo 19 en AWS con arquitectura de 3 capas

**Autor:** Gemma Fernández · **Ciclo:** 2º DAM

**Repositorio:** https://github.com/Gemma-Fernandez/aa1-odoo-aws3-capas

## Fase 1. Análisis y diseño
### 1.1 Qué es una arquitectura de 3 capas
Una arquitectura de 3 capas divide una aplicación en tres partes, y cada una tiene su función:
- **Capa de presentación:** es la única accesible desde Internet. En este proyecto la forma el balanceador de carga (ALB), que recibe a los usuarios y reparte las peticiones.
- **Capa de aplicación:** es donde se ejecuta Odoo, en servidores EC2 con Docker. Está en subredes privadas, así que no se puede entrar directamente desde Internet.
- **Capa de datos:** guarda la base de datos PostgreSQL en Amazon RDS. Es privada y solo acepta conexiones de los servidores de Odoo.

Cada capa solo se comunica con la siguiente: el usuario llega al balanceador, el balanceador a Odoo y Odoo a la base de datos.

### 1.2 Comparación con monolito y 2 capas
Ahora mismo la empresa tiene Odoo en un único servidor (monolito). Si ese servidor falla, deja de facturar y además puede perder sus datos.

| | Monolito | 2 capas | 3 capas |
|---|---|---|---|
| Organización | Todo en un servidor | Odoo y base de datos separados | Entrada, Odoo y datos separados |
| Si falla un servidor de Odoo | Se para todo | Se para, salvo que haya varios | Los demás siguen funcionando |
| Seguridad | Todo en la misma máquina expuesta | Odoo está en una subred pública | Odoo y los datos están en subredes privadas |
| Escalado | Hay que ampliar la máquina | Se pueden añadir servidores | Se añaden servidores automáticamente |
| Coste y dificultad | Bajos | Medios | Altos |

**Ventajas de las 3 capas:** el servicio sigue funcionando aunque falle un servidor o una zona de disponibilidad, puede crecer si aumenta la carga y es más seguro, porque solo se expone el balanceador.

**Inconvenientes:** cuesta más dinero, hay más elementos que configurar y es más complicado encontrar el origen de un fallo.

**Conclusión:** para una prueba o una empresa muy pequeña bastaría con un monolito. En este caso merecen la pena las 3 capas, porque cada parada impide facturar.

### 1.3 Elementos del esquema
**Red**

- **VPC (`odoo-vpc`):** red privada virtual, aquí está toda la arquitectura. Usa el rango 10.100.0.0/16.
- **Zonas de disponibilidad:** centros de datos independientes dentro de la misma región. Se usan dos para que el servicio continúe si falla una.
- **Subredes:** divisiones de la VPC. Hay seis: dos públicas, dos privadas para Odoo y dos privadas para los datos.
- **Internet Gateway:** conecta la VPC con Internet.
- **NAT Gateway:** permite que los servidores privados salgan a Internet, por ejemplo para descargar Odoo, sin que nadie pueda iniciar una conexión hacia ellos desde fuera.

**Acceso y seguridad**

- **Bastion:** servidor pequeño en una subred pública. Sirve de paso intermedio para entrar por SSH a los servidores privados.
- **Grupos de seguridad:** cortafuegos que indican qué tráfico puede entrar en cada recurso y desde dónde.

**Aplicación**

- **Application Load Balancer (ALB):** recibe a los usuarios y reparte las peticiones entre los servidores de Odoo.
- **Target Group:** lista de servidores a los que el ALB puede enviar tráfico. Comprueba si funcionan consultando `/web/login`.
- **Launch Template:** plantilla con la configuración necesaria para crear servidores de Odoo.
- **Auto Scaling Group (ASG):** mantiene entre 2 y 4 servidores, sustituye los que fallan y añade más en caso de que suba la carga.
- **EC2 con Docker:** servidores virtuales con Ubuntu que ejecutan Odoo 19 dentro de un contenedor.

**Datos**

- **Amazon EFS:** carpeta compartida por todos los servidores de Odoo. Guarda los archivos adjuntos y las sesiones.
- **Amazon RDS Multi-AZ:** base de datos PostgreSQL gestionada por AWS. Tiene una copia sincronizada en otra zona, que toma el control si falla la principal.
  
### 1.4 Diagrama propio
![Diagrama de la arquitectura](img/diagrama_odoo_GemmaFernandez.png)

- **Azul:** recorrido de los usuarios hasta Odoo, siempre a través del balanceador.
- **Naranja:** acceso de administración por SSH, a través del bastion.
- **Verde:** archivos compartidos en EFS.
- **Morado:** consultas a la base de datos y réplica en la otra zona.
- **Gris discontinuo:** salida a Internet de los servidores privados por el NAT Gateway.

### 1.5 Plan de direccionamiento
La VPC usa el rango 10.100.0.0/16 y se divide en seis subredes /24, tres en cada zona de disponibilidad.

| Subred | CIDR | AZ | Tipo | Tabla de rutas | Recursos |
|---|---|---|---|---|---|
| odoo-public-a | 10.100.1.0/24 | us-east-1a | Pública | odoo-rt-public | ALB, NAT Gateway, bastion |
| odoo-public-b | 10.100.2.0/24 | us-east-1b | Pública | odoo-rt-public | ALB |
| odoo-app-a | 10.100.3.0/24 | us-east-1a | Privada (aplicación) | odoo-rt-app | EC2 Odoo, montaje EFS |
| odoo-app-b | 10.100.4.0/24 | us-east-1b | Privada (aplicación) | odoo-rt-app | EC2 Odoo, montaje EFS |
| odoo-data-a | 10.100.5.0/24 | us-east-1a | Privada (datos) | odoo-rt-data | RDS principal |
| odoo-data-b | 10.100.6.0/24 | us-east-1b | Privada (datos) | odoo-rt-data | RDS standby |

**Tablas de rutas**

| Tabla | Ruta local | Ruta 0.0.0.0/0 |
|---|---|---|
| odoo-rt-public | 10.100.0.0/16 | Internet Gateway (odoo-igw) |
| odoo-rt-app | 10.100.0.0/16 | NAT Gateway (odoo-nat) |
| odoo-rt-data | 10.100.0.0/16 | No tiene: sin salida a Internet |

La ruta local permite que las subredes se comuniquen entre ellas. La ruta 0.0.0.0/0 indica por dónde sale el resto del tráfico.

### 1.6 Grupos de seguridad
| Grupo | Se asocia a | Entrada | Origen | Justificación |
|---|---|---|---|---|
| SG-ALB | Balanceador | HTTP 80 | 0.0.0.0/0 | Los usuarios entran desde cualquier lugar de Internet |
| SG-Bastion | Bastion | SSH 22 | Mi IP | Solo yo puedo administrar los servidores |
| SG-EC2 | Instancias Odoo | HTTP 80 | SG-ALB | Solo se llega a Odoo pasando por el balanceador |
| SG-EC2 | Instancias Odoo | SSH 22 | SG-Bastion | Solo se administra pasando por el bastion |
| SG-EFS | Puntos de montaje de EFS | NFS 2049 | SG-EC2 | Solo los servidores de Odoo usan los archivos |
| SG-Postgres | RDS | PostgreSQL 5432 | SG-EC2 | Solo Odoo consulta la base de datos |

Los grupos están encadenados: el origen de una regla es otro grupo de seguridad y no una IP. Así las reglas siguen funcionando aunque el ASG cree servidores con IP nuevas.

### 1.7 Por qué Odoo necesita EFS y RDS
El Auto Scaling Group puede eliminar un servidor si falla o si baja la carga. Al eliminarlo, se pierde lo que haya en su disco y en el contenedor. Si los datos de la empresa estuvieran ahí, esta perdería sus facturas.

Además, hay varios servidores a la vez. Si cada uno guardara sus propios datos, un archivo subido en uno no aparecería en los demás.

Por eso los datos se guardan fuera de los servidores:

- **RDS** guarda la base de datos: clientes, facturas, productos y usuarios.
- **EFS** guarda los archivos adjuntos y las sesiones, para que el usuario pueda seguir conectado aunque le atienda otro servidor.

De esta forma los servidores se pueden sustituir sin perder información.

### 1.8 Estimación de costes

He calculado el coste con AWS Pricing Calculator para la región us-east-1, con todo encendido las 24 horas y pago bajo demanda.

| Servicio | Configuración | Coste mensual |
|---|---|---|
| EC2 (Odoo) | 2 t3.small con 20 GB de disco cada una | 33,57 USD |
| EC2 (bastion) | 1 t3.micro con 8 GB de disco | 8,23 USD |
| RDS PostgreSQL | db.t3.micro Multi-AZ con 20 GB | 30,88 USD |
| EFS | 5 GB de almacenamiento estándar | 1,95 USD |
| VPC | 1 NAT Gateway y 4 IP públicas | 47,90 USD |
| Balanceador | 1 Application Load Balancer | 16,72 USD |
| **Total** | | **139,25 USD al mes (1.671 USD al año)** |

[Ver la estimación en AWS Pricing Calculator](https://calculator.aws/#/estimate?id=9135ebbcd1c5b13e681c130209db22697212c563)

![Estimación de costes](img/estimacion-costes.png)

El mayor gasto es la red: el NAT Gateway y las IP públicas suponen un 34 % del total. El precio no incluye impuestos y puede subir si el Auto Scaling Group añade servidores.

**Nota:** la calculadora me obliga a rellenar el NAT Gateway regional. Lo he puesto con 0 GB, así que no suma coste.

**Cómo se podría ahorrar:** con un compromiso de uso de 1 o 3 años (Savings Plans) o apagando el bastion cuando no se use.

## Fase 2. Red y seguridad
### 2.1 VPC
He creado la VPC `odoo-vpc` con el rango 10.100.0.0/16 en la región us-east-1. También he activado los nombres de host y la resolución de DNS, porque hacen falta para montar EFS por su nombre.

![VPC](img/fase2-vpc.png)

### 2.2 Subredes
He creado las seis subredes del plan de direccionamiento, tres en cada zona. Solo las dos públicas asignan una IP pública automáticamente.

![Subredes](img/fase2-subredes.png)

### 2.3 Internet Gateway y tablas de rutas
He creado `odoo-igw` y lo he conectado a la VPC. Después he creado tres tablas de rutas y he asociado dos subredes a cada una.

![Tablas de rutas](img/fase2-tabla-rutas.png)

La tabla `odoo-rt-public` envía el tráfico 0.0.0.0/0 al Internet Gateway. Esa ruta es la que hace que sus subredes sean públicas.

![Rutas de la tabla pública](img/fase2-rt-public.png)

### 2.4 Grupos de seguridad
He creado los cinco grupos encadenados entre sí. Solo he configurado las reglas de entrada, porque los grupos de seguridad tienen estado: si una petición puede entrar, su respuesta puede salir. Durante la ejecución escribí mal un grupo y tuve que copiarlo y borrar el otro porque el nombre no se puede editar.

**SG-ALB:** acepta HTTP desde Internet.

![SG-ALB](img/fase2-sg-alb.png)

**SG-Bastion:** acepta SSH solo desde mi IP, que he tapado en la captura.

![SG-Bastion](img/fase2-sg-bastion.png)

**SG-EC2:** acepta HTTP desde el balanceador y SSH desde el bastion.

![SG-EC2](img/fase2-sg-ec2.png)

**SG-EFS:** acepta NFS solo desde los servidores de Odoo.

![SG-EFS](img/fase2-sg-efs.png)

**SG-Postgres:** acepta PostgreSQL solo desde los servidores de Odoo.

![SG-Postgres](img/fase2-sg-postgres.png)

### 2.5 NAT Gateway
He creado `odoo-nat` en la subred pública de la zona A, con una IP elástica. Así los servidores privados pueden descargar Docker y Odoo sin ser accesibles desde Internet.

![NAT Gateway](img/fase2-nat.png)

En `odoo-rt-app` he añadido la ruta 0.0.0.0/0 hacia el NAT Gateway. La tabla `odoo-rt-data` se queda solo con la ruta local, sin salida a Internet.

![Rutas de la tabla de aplicación](img/fase2-rt-app.png)

### 2.6 Bastion
He lanzado `odoo-bastion`, una t3.micro con Amazon Linux 2023, en `odoo-public-a` y con el grupo SG-Bastion. Me conecto por SSH con la clave del laboratorio.

![Conexión SSH al bastion](img/fase2-ssh-bastion.png)

### 2.7 Mapa de recursos
El mapa muestra las seis subredes, sus tablas de rutas y las dos salidas: el Internet Gateway y el NAT Gateway.

![Mapa de recursos](img/fase2-mapa-recursos.png)

## Fase 3. Datos y primera instancia
## Fase 4. Presentación, Auto Scaling y pruebas
