# AA1 - Odoo 19 en AWS con arquitectura de 3 capas

**Autor:** Gemma Fernández · **Ciclo:** 2º DAM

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
- 
### 1.5 Plan de direccionamiento
### 1.6 Grupos de seguridad
### 1.7 Por qué Odoo necesita EFS y RDS
### 1.8 Estimación de costes

## Fase 2. Red y seguridad
## Fase 3. Datos y primera instancia
## Fase 4. Presentación, Auto Scaling y pruebas
