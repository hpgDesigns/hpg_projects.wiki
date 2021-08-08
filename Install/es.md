Esta página contiene el procedimiento oficial de instalación para todas
las plataformas. Nótese que estas instalaciones de
[ENIGMA](ENIGMA "wikilink") incluyen por defecto el
[Plugin/es](Plugin/es "wikilink") y
[LateralGM/es](LateralGM/es "wikilink") (que se usa como IDE para
ENIGMA). Para instalar y utilizar ENIGMA requieres tener instalado
[Entorno de Tiempo de Ejecución de Java](http://www.java.com/en/) (Java
Runtime Environment, JRE), ya que es un recurso usado por LateralGM.

Si tienes problemas al instalar, por favor postea en [los
foros](http://enigma-dev.org/forums) o en nuestro canal
[IRC](http://enigma-dev.org/forums/index.php?board=45.0). Una vez que la
instalación se complete, se recomienda probar el software para verificar
su funcionalidad, ejecutando algún juego de ejemplo (al fondo de esta
página hay un par), o incluso ejecutando un proyecto vacío de
LateralGM.

## Windows

![Windows.png](Windows.png "Windows.png")

  - **Descarga:** [ZIP portable de
    ENIGMA](https://www.dropbox.com/s/q8v1ry4nbtaw1m1/ENIGMA%20Portable.exe)
    (60.6MB)

Éste es un comprimido de 7zip ejecutable, autoextraíble que creamos para
mayor practicidad. Contiene todo lo necesario para correr ENIGMA.

Una vez que el archivo se extraiga, haz click en el archivo ENIGMA.exe
dentro de la nueva carpeta, y se creará ENIGMA/LGM. Para hacer un acceso
directo basta con hacer click derecho en ENIGMA.exe e ir a Enviar
a\>Escritorio. La primera vez que ejecutes ENIGMA.exe, autmáticamente
descargará la versión actual del repositorio, antes de ejecutar LGM, así
que ten paciencia.

¡Eso debería bastar\!

*Nota para usuarios de Windows 8: Si ENIGMA no se instala correctamente,
intenta ejecutarlo como administrador. Este consejo también va para
correr ENIGMA, estando ya instalado*

## Linux

![Linux.png](Linux.png "Linux.png")

### Instalación desde la fuente

Actualmente no hay paquetes de Linux hechos, pero puedes revisar el
repositorio y [compilar e instalar desde el código
fuente](Install_Source/es "wikilink").

## Mac

![Apple.png](Apple.png "Apple.png")
\=== Source Installation === El repositorio para Mac es inestable y se
duda que vaya a funcionar. Pero eres libre de intentarlo, [compilándolo
e instalándolo desde el código fuent](Install_Source/es "wikilink").

## Other

If your platform is not listed, it may or may not be supported. You're
welcome to try and install ENIGMA anyways either using any of the above
methods, or by checking out from the
[Repository](Install:Git "wikilink"), and let us know if it works.
Please also share any additional steps you may have needed to get it to
work.

## Compiling a Sample Game

After installation, it is a good idea to try compiling a sample game, as
this will make sure the installation was done successfully. Note that
the first time you compile a game it can take several minutes, however
after this it will usually only take a few seconds, even when compiling
another game. It's a good idea to start with a known working game
instead of using one of your own; here is one:

  - <http://dl.dropbox.com/u/9975312/Games/Catch_the_Clown.gmk>

Open the game in LateralGM (by using *File \> Open*) then in the
*ENIGMA* menu at the top click the *Run* button. In Windows you can also
right-click the file and select open with -\> then browse to the
location of ENIGMA.exe and choose this.

After you run the compile will either be successful, in which case you
will be greeted with a playable game, or it will fail and will show an
error in its backlog. Starting from the bottom of the log and working
your way up, you can probably find the problem (usually highlighted in
red). Alternatively, if you don't understand it, copy and paste the full
log into a [pastebin website](http://pastebin.com) and ask for help on
either the [forums](http://enigma-dev.org/forums/index.php?board=29.0)
or the [IRC](IRC "wikilink").

Note if you want more games to try afterwards check out some user posted
games on our EDC: <http://enigma-dev.org/edc/games.php?action=list>
__NOTOC__