## Bienvenida
Bienvenido a la página Wiki de Rpi401!
Para poder tener acceso a la creación de páginas Wiki se debió cambiar la visibilidad del repositorio de Privada a Pública.
El primer paso realizado hoy (20220622) fue instalar la tarjeta del computador Raspberry Pi 4 en un contenedor MazerPi, el cual contiene un ventilador para el enfriamiento del Rpi4 y diferentes disipadores de calor.
Lo próximo a realizar es empezar a utilizar el Rpi4. Empezaré leyendo el siguiente enlace recomendado por el fabricante: https://www.raspberrypi.com/products/raspberry-pi-4-model-b/

**20220623. Sesión 2**.

Se configuró el Rpi4 y funcionó correctamente.

## Raspberry Pi OS
### Introducción
El Raspberry Pi OS es un sistema operativo gratis, basado en la distribución Linux Debian. Es el sistema operativo recomendado para el uso normal del Raspberry Pi. El Sistema Operativo viene con más de 35.000 paquetes: un montón de software precompilado  en un formato que facilita la instalación en el Raspberry Pi.

El Raspberry Pi OS está bajo desarrollo activo, con un énfasis en la mejora de la estabilidad y el desempeño de muchos de los paquetes Debian que son posibles trabajar en el Raspberry Pi. 

### Actualizando y Mejorando el Raspberry Pi OS
Es importante mantener actualizado el Raspberry Pi, por razones de seguridad, de desempeño y para estar libres de fallas ("bugs").

### Usando el paquete APT
La forma más fácil de manejar, instalar, mejorar a una nueva versión y remover software es usar el paquete APT (Herramienta de Empaquetamiento Avanzado) de Debian. Para actualizar el software de Raspberry Pi OS, se puede usar la herramienta **apt** desde una ventana de Terminal.

#### Manteniendo actualizado a la fecha el Sistema Operativo
APT mantiene una lista de los códigos fuentes de software en el Raspberry Pi en un archivo en /etc/apt/sources.list. Antes de instalar el software, se debería actualizar la lista de paquetes con **apt update**. Para hacer esto, se abre una ventana Terminal y se escribe:

`sudo apt update`

Después, se mejora a las nuevas versiones (**upgrade**) de todos los paquetes instalados a las últimas versiones con el siguiente comando:

`sudo apt full-upgrade`

Note que `full-upgrade` es usado en preferencia a un simple `upgrade`, ya que el recoge los cambios de dependencias que se puedan haber hecho entre los paquetes.

El kernel y el firmware del Raspberry Pi son instalados como un paquete Debian y se actualizan el mismo procedimiento descrito anteriormente. Estos paquetes no son actualizados muy frecuentemente y solo se actualizados después de unas pruebas extensas.

Cuando se mueve una tarjeta SD existente a un nuevo modelo Raspberry Pi, se puede necesitar actualizar primero el kernel y el firmware usando el anterior procedimiento.

#### Corriendo fuera de espacio
Cuando se corre `sudo apt full-upgrade`, se mostrará el volumen de datos que será descargado y el espacio que se tomará en la tarjeta SD. 

Es valioso chequear con `df -h` que se cuenta con el suficiente espacio de disco libre, ya que desafortunadamente `apt` no hace esto por Usted. También, esté atento a que los archivos de los paquetes descargados (archivos `.deb`) son mantenidos en `/var/cache/apt/archives`. Estos archivos se pueden remover para liberar espacio con `sudo apt clean`(o `sudo apt-get clean` en las versiones más viejas de apt).  

#### Mejorando (**upgrading**) versiones anteriores del Sistema Operativo
El mejoramiento  de una imagen es posible, pero no está garantizado que trabaje en cada circunstancia y no se recomienda. Si desea tratar de mejorar la versión de su sistema operativo, se sugiere fuertemente hacer una copia de respaldo primero.

La última versión de Raspberry Pi OS está basado en la distribución Linux **Debian Bullseye**. Las versiones anteriores estaban basadas en las distribución Linux **Buster**.

#### Buscando software
Se pueden buscar los archivos para un paquete con una palabra clave dada con `apt-cache search`:

`apt-cache search locomotive`

`sl - Correct you if you type ´sl' by mistake`

Se puede ver más información acerca de un paquete antes de instalarlo con `apt-cache show`.

`apt-cache show sl`

#### Instalando un paquete con APT

`sudo apt install tree`

Cuando se escribe este comando, el sistema le informa al usuario cuanto espacio en el disco duro tomará el paquete y solicita la confirmación de instalación del paquete. Entrando Y o Enter, permitirá que ocurra la instalación. ESto puede ser pasado por alto ("bypassed") añadiendo la bandera -y al comando.

`sudo apt install tree -y`

#### Desinstalando un paquete con APT
Se puede desinstalar unn paquete con `apt remove`.

`sudo apt remove tree`

El usuario es requerido a confirmar la remoción. De nuevo, esto se puede pasar por alto con la bandera -y en el comando.

Se puede escoger remover el paquete con sus archivos de configuración asociados, con `apt purge`.

`sudo apt purge tree`

### Usando rpi-update
`rpi-update` es una aplicación de línea de comando que actualizará el kernel de su Raspberry Pi OS y el firmware de VideoCore a las últimas versiones de pre-lanzamiento.

Las versiones de software de pre-lanzamiento no están garantizados que trabajen. No se deberían usar a menos que sea recomendado por los ingenieros de Raspberry.

#### Qué hace?

## Reproduciendo Audio y Video
Las versiones anteriores, basados en la distribución Buster, utilizaban la aplicación **OMXPlayer**. La nueva versión basada en Bullseye, usa la alternativa recomendada **VLC**.

## Python
Python es un poderoso lenguaje de programación que es fácil de leer y de escribir y, con el Raspberry Pi, nos permite conectar nuestro proyecto al mundo real.

### Thonny
La introducción más fácil a Python es a través de **Thonny**, un ambiente de desarrollo de Python 3.Se puede abrir Thonny del menú de aplicaciones del escritorio.

Thonny le ofrece un ambiente REPL(Read-Evaluate-Print-Loop), en el cual Usted puede entrar comandos Python. Como es un ambiente REPL, se puede obtener la salida de los comandos impresos en la pantalla sin tener que usar **print**. En la aplicación Thonny,la aplicación REPL es llamada la **ventana Shell**.

Se pueden usar variables si se necesitan, pero también se puede usar como una calculadora. Por ejemplo:

`>>> 1 + 2`

`3`

`>>> nombre = "Sara"`

`>>> "Hola " + nombre`

`'Hola Sara'`
 
### Uso básico de Python
El programa de Hola mundo en Python es el siguiente:

`print("Hola mundo")`

Tan simple como eso.

Para tener acceso al programa Python se escribe `python` en una pantalla Terminal.

#### Indentación
Algunos lenguajes usan llaves ({}) para envolver alrededor de las líneas de código que deben permanecer juntas, y dejan al escritor la tarea que estas líneas aparezcan visualmente anidadas. Sin embargo, Python no usa las llaves sino que requiere de la indentación para establecer el anidamiento. Por ejemplo, un lazo `for` se escribe en Python así:

`for i in range(10):`

`   print("Hola")`

La indentación es aquí necesaria. Una segunda línea indentada debería ser parte del lazo, y una segunda línea no indentada debería estar fuera del lazo. Por ejemplo:

`for i in range(2):`
`   print("A")`
`   print("B")`

Este programa debería imprimir dos veces A, B. Mientras que el siguiente programa:

`for i in range(2):`
`    print("A")`
`print ("B")`

Imprime dos veces la letra A y un sola vez la letra B. La impresión de la letra B no está incluida en el lazo for.

#### Variables









