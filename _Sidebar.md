_Nombres de paquetes que desea documentar, separados por espacios, por ejemplo java.lang java.lang.reflect java.awt. Si también desea documentar los subpaquetes, use la -subpackagesopción para especificar los paquetes._
_De forma predeterminada, javadocbusca los paquetes especificados en el directorio y subdirectorios actuales. Utilice la -sourcepathopción para especificar la lista de directorios donde buscar paquetes._
_archivos fuente_
_Nombres de los archivos fuente de Java que desea documentar, separados por espacios, por ejemplo Class.java Object.java Button.java. De forma predeterminada, javadocbusca las clases especificadas en el directorio actual. Sin embargo, puede especificar la ruta completa al archivo de clase y utilizar caracteres comodín, por ejemplo /home/src/java/awt/Graphics*.java. También puede especificar la ruta relativa al directorio actual._
_opciones_
_Opciones de la línea de comandos, separadas por espacios. Ver opciones ._
_@argfiles_
_Nombres de archivos que contienen una lista de javadocopciones de comando, nombres de paquetes y nombres de archivos de origen en cualquier orden._
_Descripción_
_El javadoccomando analiza las declaraciones y los comentarios de la documentación en un conjunto de archivos fuente de Java y produce un conjunto correspondiente de páginas HTML que describen (por defecto) las clases públicas y protegidas, clases anidadas (pero no clases internas anónimas), interfaces, constructores, métodos. y campos. Puede utilizar el javadoccomando para generar la documentación de la API o la documentación de implementación para un conjunto de archivos fuente._
_Puede ejecutar el javadoccomando en paquetes completos, archivos fuente individuales o ambos. Al documentar paquetes completos, puede usar la -subpackagesopción para recorrer de forma recursiva un directorio y sus subdirectorios, o para pasar una lista explícita de nombres de paquetes. Cuando documente archivos fuente individuales, pase una lista de nombres de archivos fuente Java. Ver ejemplos simples ._
_Conformidad_
_El doclet estándar no valida el contenido de los comentarios de la documentación para verificar su conformidad ni intenta corregir ningún error en los comentarios de la documentación. Tenga en cuenta los problemas que pueden surgir al generar una salida no conforme o una salida que contenga contenido ejecutable, como JavaScript, al ejecutar el javadoccomando._

_Procesar archivos de origen_
_El javadoccomando procesa archivos que terminan en fuente y otros archivos descritos en Archivos fuente . Si ejecuta el javadoccomando pasando nombres de archivos de origen individuales, puede determinar exactamente qué archivos de origen se procesan. Sin embargo, no es así como la mayoría de los desarrolladores quieren trabajar, porque es más sencillo pasar los nombres de los paquetes. El javadoccomando se puede ejecutar de tres formas sin especificar explícitamente los nombres de los archivos de origen. Puede pasar los nombres de los paquetes, usar la -subpackagesopción o usar comodines con los nombres de los archivos fuente. En estos casos, el javadoccomando procesa un archivo fuente solo cuando el archivo cumple con todos los siguientes requisitos:_
_•	El prefijo del nombre de archivo (con .javaeliminado) es un nombre de clase válido._
_•	El nombre de la ruta relativa a la raíz del árbol de origen es un nombre de paquete válido después de que los separadores se conviertan en puntos._
_•	La declaración del paquete contiene el nombre del paquete válido._
_Procesamiento de enlaces_
_Durante una ejecución, el javadoccomando agrega enlaces de referencias cruzadas a los nombres de paquetes, clases y miembros que se documentan como parte de esa ejecución. Los enlaces aparecen en los siguientes lugares. Consulte Etiquetas Javadoc para obtener una descripción de las etiquetas _
_•	Declaraciones (tipos de retorno, tipos de argumentos y tipos de campo)._
_•	Consulte también las secciones que se generan a partir de @seeetiquetas._
_•	Texto en línea generado a partir de {@link}etiquetas._
_•	Nombres de excepción generados a partir de @throwsetiquetas._
_•	Se especifica mediante enlaces a miembros de la interfaz y enlaces de Anulación a miem-bros de la clase. Consulte Herencia de comentarios de método ._
_•	Tablas de resumen que enumeran paquetes, clases y miembros._
_•	Árboles de herencia de paquetes y clases._
_•	El índice._
_Puede agregar enlaces al texto existente para clases no incluidas en la línea de comando (pero generadas por separado) mediante las opciones -linky -linkoffline._



_Cómo el Lanzador de Java busca clases_
_El lanzador de Java, java , inicia la máquina virtual de Java. La máquina virtual busca y carga clases en este orden:_
_•	Clases de Bootstrap : clases que componen la plataforma Java, incluidas las cla-ses rt.jary varios otros archivos jar importantes._
_•	Clases de extensión : clases que utilizan el mecanismo de extensión de Java. Estos se empaquetan como .jararchivos ubicados en el directorio de extensiones._
_•	Clases de usuario : clases definidas por desarrolladores y terceros que no aprovechan el mecanismo de extensión. Identifica la ubicación de estas clases usando la opción -classpath en la línea de comando (el método preferido) o usando la variable de en-torno CLASSPATH. (Consulte Configuración de Classpath para Windows o Unix )._
_En efecto, estas tres rutas de búsqueda se unen para formar una ruta de clases simple. Esto es similar a la ruta de clases "plana" utilizada anteriormente, pero el modelo actual tiene algunas diferencias importantes:_
_•	Es relativamente difícil "ocultar" u omitir accidentalmente las clases bootstrap._
_•	En general, solo debe especificar la ubicación de las clases de usuario. Las clases de Bootstrap y las clases de extensión se encuentran "automáticamente"._
_•	Las clases de herramientas están ahora en un archivo separado ( tools.jar ) y solo se pueden usar si están incluidas en la ruta de clases del usuario (que se explicará en breve)._
_Cómo el Lanzador de Java encuentra las clases de Bootstrap_
_Las clases Bootstrap son las clases que implementan la plataforma Java 2. Las clases de Bootstrap están en el rt.jary varios otros archivos jar en el jre/libdirectorio. Estos archivos se especifican mediante el valor de la ruta de clase de arranque que se almacena en la sun.boot.class.pathpropiedad del sistema. Esta propiedad del sistema es solo para referencia y no debe modificarse directamente._
_Es muy poco probable que necesite redefinir la ruta de clases de arranque. La opción no estándar, -Xbootclasspath , le permite hacerlo en esas circunstancias raras en las que es necesario utilizar un conjunto diferente de clases principales._
_Tenga en cuenta que las clases que implementan las herramientas del SDK de Java 2 están en un archivo separado de las clases de arranque. El archivo de herramientas es el archivo del SDK /lib/tools.jar. Las herramientas de desarrollo agregan este archivo a la ruta de clases del usuario al invocar el lanzador. Sin embargo, esta ruta de clase de usuario aumentada solo se usa para ejecutar la herramienta. Las herramientas que procesan el código fuente, javac y javadoc , utilizan la ruta de clases original, no la versión aumentada. (Para obtener más información, consulte Cómo encontrar clases Javac y Javadoc , a continuación)._
_Cómo el Lanzador de Java encuentra clases de extensión_
_Las clases de extensión son clases que amplían la plataforma Java. Se asume que cada .jararchivo en el directorio de extensiones, jre / lib / ext , es una extensión y se carga usando Java Extension Framework . No se encontrarán archivos de clases sueltos en el directorio de extensión. Deben estar contenidos en un archivo .jar (o archivo .zip ). No se proporciona ninguna opción para cambiar la ubicación del directorio de extensión._
_Si el directorio jre / lib / ext contiene varios .jararchivos y esos archivos contienen clases con el mismo nombre, como:_
_smart-extension1_0.jar contains class smart.extension.Smart_
_smart-extension1_1.jar contains class smart.extension.Smart_

_Detalles de procesamiento_
_El javadoccomando produce un documento completo cada vez que se ejecuta. No realiza compilaciones incrementales que modifiquen o incorporen directamente los resultados de ejecuciones anteriores. Sin embargo, el javadoccomando puede vincularse a resultados de otras ejecuciones._
_La javadocimplementación del comando requiere y se basa en el compilador de Java. El javadoccomando llama a parte del javaccomando para compilar las declaraciones e ignorar las implementaciones de los miembros. El javadoccomando crea una rica representación interna de las clases que incluye la jerarquía de clases y utiliza relaciones para generar el HTML. El javadoccomando también recoge la documentación proporcionada por el usuario de los comentarios de la documentación en el código fuente. Consulte los comentarios sobre la documentación ._
_El javadoccomando se ejecuta en archivos de origen que son archivos de código auxiliar puros sin cuerpos de método. Esto significa que puede escribir comentarios de documentación y ejecutar el javadoccomando en las primeras etapas del diseño antes de la implementación de la API._
_Depender del compilador garantiza que la salida HTML se corresponda exactamente con la implementación real, que puede depender de código fuente implícito, en lugar de explícito. Por ejemplo, el javadoccomando documenta los constructores predeterminados que están presentes en los archivos de clases compilados pero no en el código fuente._
_En muchos casos, el javadoccomando le permite generar documentación para archivos fuente con código incompleto o erróneo. Puede generar documentación antes de que finalice toda la depuración y resolución de problemas. El javadoccomando realiza una comprobación primitiva de los comentarios de la documentación._


_Cómo el Lanzador de Java encuentra clases de usuario_
_Las clases de usuario son clases que se basan en la plataforma Java. Para encontrar clases de usuario, el lanzador se refiere a la ruta de clase de usuario : una lista de directorios, archivos JAR y archivos ZIP que contienen archivos de clases._
_Un archivo de clase tiene un nombre de subruta que refleja el nombre completo de la clase. Por ejemplo, si la clase com.mypackage.MyClassse almacena en /myclasses, /myclassesdebe estar en la ruta de clase del usuario y la ruta completa al archivo de clase debe ser / myclasses/com/mypackage/MyClass.class. Si la clase se almacena en un archivo con nombre myclasses.jar, myclasses.jardebe estar en la ruta de la clase del usuario y el archivo de clase se debe almacenar en el archivo como com/mypackage/MyClass.class._


_La ruta de clases del usuario se especifica como una cadena, con dos puntos ( :) que separan las entradas de la ruta de clases en Solaris y un punto y coma ( ;) que separan las entradas en los sistemas Microsoft Windows. El lanzador de Java coloca la cadena de ruta de clase de usuario en la java.class.path propiedad del sistema. Las posibles fuentes de este valor son:_
_•	El valor predeterminado, " .", lo que significa que los archivos de clase de usuario son to-dos los archivos de clase en el directorio actual (o debajo de él, si están en un paquete)._
_•	El valor de la variable de entorno CLASSPATH , que reemplaza el valor predeterminado._
_•	El valor de la opción de línea de comando -cp o -classpath , que anula tanto el valor pre-determinado como el valor CLASSPATH ._
_•	El archivo JAR especificado por la opción -jar , que anula todos los demás valores. Si se utiliza esta opción, todas las clases de usuario deben provenir del archivo especificado._
_Cómo el Lanzador de Java encuentra clases de ruta de clase JAR_
_Un archivo JAR generalmente contiene un "manifiesto", un archivo que enumera el contenido del JAR. El manifiesto puede definir una ruta de clase JAR, que amplía aún más la ruta de clase (pero solo mientras se cargan clases desde ese JAR). Las clases a las que se accede mediante una ruta de clase JAR se encuentran en el siguiente orden:_
_•	En general, las clases referenciadas por una entrada de ruta de clase JAR se encuentran como si fueran parte del archivo JAR. Los archivos JAR que aparecen en la ruta de clase JAR se buscan después de cualquier entrada de ruta de clase anterior y antes de cualquier entrada que aparezca más adelante en la ruta de clase._
_•	Sin embargo, si la ruta de clase JAR apunta a un archivo JAR que ya se buscó (por ejem-plo, una extensión o un archivo JAR que se enumeró anteriormente en la ruta de clase), ese archivo JAR no se volverá a buscar. (Esta optimización mejora la eficiencia y evita bús-quedas circulares). Dicho archivo JAR se busca en el punto en el que aparece, antes en la ruta de clases._
_•	Si un archivo JAR se instala como una extensión, se ignorará cualquier ruta de clase JAR que defina. Se presume que todas las clases requeridas por una extensión son parte del SDK o que se han instalado como extensiones._
_Cómo encuentran clases Javac y JavaDoc_
_Las herramientas javac y javadoc utilizan archivos de clase de dos formas distintas:_
_•	Como cualquier aplicación Java, javac y javadoc deben cargar varios archivos de clase para poder ejecutarse._
_•	Para procesar el código fuente en el que operan, javac y javadoc deben obtener informa-ción sobre los tipos de objetos utilizados en el código fuente._
_Los archivos de clase que se utilizan para resolver las referencias al código fuente son en su mayoría los mismos archivos de clase que se utilizan para ejecutar javac y javadoc . Pero hay algunas excepciones importantes:_
_# _•	Tanto javac como javadoc a menudo resuelven referencias a clases e interfaces que no tienen nada que ver con la implementación de javac o javadoc . La información sobre las clases e interfaces de usuario a las que se hace referencia puede estar presente en forma de archivos de clases, archivos de código fuente o ambos.
•	Las clases de herramientas de tools.jarsolo se utilizan para ejecu-tar javac y javadoc . Las clases de herramientas no se utilizan para resolver referencias de código fuente a menos tools.jarque estén en la ruta de clases del usuario.
•	Un programador puede querer resolver la clase de arranque o las referencias de clase de extensión utilizando una implementación alternativa de la plataforma Ja-va. Tanto javac como javadoc admiten esto con sus opciones -bootclasspath y -extdirs . El uso de estas opciones no modifica el conjunto de archivos de clase que se uti-lizan para ejecutar las herramientas javac o javadoc .
Si una clase referenciada se define tanto en un archivo de clase como en un archivo fuente, javadoc siempre usa el archivo fuente (javadoc nunca compila archivos fuente). En la misma situación, javac usa archivos de clase, pero automáticamente recompila cualquier archivo de clase que determina que está desactualizado. Las reglas para la recompilación automática están documentadas en el documento javac para Windows o Unix .
De forma predeterminada, javac y javadoc buscan en la ruta de clases del usuario tanto los archivos de clases como los archivos de código fuente. Si se especifica la opción -sourcepath , javac y javadoc buscan archivos de origen solo en la ruta de archivo de origen especificada, mientras siguen buscando archivos de clase en la ruta de clase del usuario.
**### ### Políticas de seguridad y carga de clases**
Para ser utilizada, un cargador de clases debe cargar una clase o interfaz. El uso de un cargador de clases en particular determina una política de seguridad asociada con el cargador de clases.
Un programa puede cargar una clase o interfaz llamando al método loadClass de un objeto cargador de clases. Pero generalmente un programa carga una clase o interfaz simplemente refiriéndose a ella. Esto invoca un cargador de clases interno, que puede aplicar una política de seguridad a las clases de extensión y usuario. Si la política de seguridad no se ha habilitado, todas las clases son "confiables". Incluso si la política de seguridad está habilitada, no se aplica a las clases de arranque, que siempre son "de confianza".

Cómo encuentran clases Javac y JavaDoc
Las herramientas javac y javadoc utilizan archivos de clase de dos formas distintas:
•	Como cualquier aplicación Java, javac y javadoc deben cargar varios archivos de clase para poder ejecutarse.
•	Para procesar el código fuente en el que operan, javac y javadoc deben obtener informa-ción sobre los tipos de objetos utilizados en el código fuente.
Los archivos de clase que se utilizan para resolver las referencias al código fuente son en su mayoría los mismos archivos de clase que se utilizan para ejecutar javac y javadoc . Pero hay algunas excepciones importantes:
•	Tanto javac como javadoc a menudo resuelven referencias a clases e interfaces que no tienen nada que ver con la implementación de javac o javadoc . La información sobre las clases e interfaces de usuario a las que se hace referencia puede estar presente en forma de archivos de clases, archivos de código fuente o ambos.
•	Las clases de herramientas de tools.jarsolo se utilizan para ejecu-tar javac y javadoc . Las clases de herramientas no se utilizan para resolver referencias de código fuente a menos tools.jarque estén en la ruta de clases del usuario.
•	Un programador puede querer resolver la clase de arranque o las referencias de clase de extensión utilizando una implementación alternativa de la plataforma Ja-va. Tanto javac como javadoc admiten esto con sus opciones -bootclasspath y -extdirs . El uso de estas opciones no modifica el conjunto de archivos de clase que se uti-lizan para ejecutar las herramientas javac o javadoc .
Si una clase referenciada se define tanto en un archivo de clase como en un archivo fuente, javadoc siempre usa el archivo fuente (javadoc nunca compila archivos fuente). En la misma situación, javac usa archivos de clase, pero automáticamente recompila cualquier archivo de clase que determina que está desactualizado. Las reglas para la recompilación automática están documentadas en el documento javac para Windows o Unix .
De forma predeterminada, javac y javadoc buscan en la ruta de clases del usuario tanto los archivos de clases como los archivos de código fuente. Si se especifica la opción -sourcepath , javac y javadoc buscan archivos de origen solo en la ruta de archivo de origen especificada, mientras siguen buscando archivos de clase en la ruta de clase del usuario.
### ### # Doclets Javadoc


Puede personalizar el contenido y el formato de la javadocsalida del comando con doclets. El javadoccomando tiene un doclet integrado predeterminado, llamado doclet estándar, que genera documentación de API con formato HTML. Puede modificar o crear una subclase del doclet estándar, o escribir su propio doclet para generar HTML, XML, MIF, RTF o cualquier formato de salida que desee.
Cuando no se especifica un doclet personalizado con la -docletopción, el javadoccomando usa el doclet estándar predeterminado. El javadoccomando tiene varias opciones que están disponibles independientemente del doclet que se esté utilizando. El doclet estándar agrega un conjunto complementario de opciones de línea de comandos. 
### Archivos fuente
El **javadoccomando **genera resultados que se originan en los siguientes tipos de archivos fuente: archivos fuente en lenguaje Java para clases ( .java), archivos de comentarios de paquetes, archivos de comentarios de descripción general y varios archivos sin procesar. En esta sección también se describen los archivos de prueba y los archivos de plantilla que también pueden estar en el árbol de origen, pero que debe asegurarse de no documentar.
### Archivos de origen de clase
Cada clase o interfaz y sus miembros pueden tener sus propios comentarios de documentación contenidos en un archivo fuente. **Consulte los comentarios sobre la documentación .**
### Paquetes de archivos de comentarios
Cada paquete puede tener su propio comentario de documentación, contenido en su propio archivo fuente, que el javadoccomando fusiona en la página de resumen del paquete generado. Por lo general, incluye en este comentario cualquier documentación que se aplique a todo el paquete.
Para crear un archivo de comentarios de paquete, puede colocar sus comentarios en uno de los siguientes archivos:
•	El package-info.javaarchivo puede contener la declaración del paquete, las anota-ciones del paquete, los comentarios del paquete y las etiquetas Javadoc. Este archivo es el preferido.
•	El package.htmlarchivo contiene solo comentarios de paquetes y etiquetas Java-doc. Sin anotaciones en el paquete.
Un paquete puede tener un solo package.htmlarchivo o un solo package-info.javaarchivo, pero no ambos. Coloque cualquiera de los archivos en el directorio del paquete en el árbol de origen con sus archivos de origen.
El archivo package-info.java
El package-info.javaarchivo puede contener un comentario de paquete de la siguiente estructura. El comentario se coloca antes de la declaración del paquete.
Nota: Los separadores de comentarios /**y */deben estar presentes, pero los asteriscos iniciales en las líneas intermedias pueden omitirse.
El archivo package.html
El package.htmlarchivo puede contener un comentario de paquete de la siguiente estructura. El comentario se coloca en el <body>elemento.
### Declaraciones de API generadas
El javadoccomando genera una declaración al comienzo de cada clase, interfaz, campo, constructor y descripción del método para ese elemento de la API. Por ejemplo, la declaración de la Booleanclase es:
public clase final booleana
extiende el objeto
implementa Serializable
La declaración del Boolean.valueOfmétodo es:
public static boolean valueOf (String s)
El javadoccomando puede incluir el modificadores public, protected, private, abstract, final, static, transient, y volatile, aunque no synchronizedo native. Los modificadores synchronizedy nativese consideran detalles de implementación y no forman parte de la especificación de la API.
En lugar de depender de la palabra clave synchronized, las API deben documentar su semántica de simultaneidad en la descripción principal del comentario. Por ejemplo, una descripción podría ser: Una sola enumeración no puede ser utilizada por varios subprocesos al mismo tiempo. El documento no debe describir cómo lograr esta semántica. Como otro ejemplo, si bien la Hashtableopción debe ser segura para subprocesos, no hay razón para especificar que se logre sincronizando todos sus métodos exportados. Es mejor reservarse el derecho de sincronizar internamente en el nivel de depósito para una mayor simultaneidad.
## ### Colocación de comentarios
Los comentarios de documentación se reconocen solo cuando se colocan inmediatamente antes de las declaraciones de clase, interfaz, constructor, método o campo. Los comentarios de documentación colocados en el cuerpo de un método se ignoran. El javadoccomando reconoce solo un comentario de documentación por declaración de declaración. Consulte Dónde se pueden utilizar las etiquetas .
Un error común es poner una importdeclaración entre el comentario de la clase y la declaración de la clase. No coloque una importdeclaración en esta ubicación porque el javadoccomando ignora el comentario de la clase.
### Etiquetas Javadoc
El javadoccomando analiza etiquetas especiales cuando están incrustadas en un comentario de documentación de Java. Las javadocetiquetas le permiten generar automáticamente una API completa y bien formateada a partir de su código fuente. Las etiquetas comienzan con un signo arroba ( @) y distinguen entre mayúsculas y minúsculas. Deben escribirse con letras mayúsculas y minúsculas como se muestra. Una etiqueta debe comenzar al principio de una línea (después de los espacios iniciales y un asterisco opcional) o se trata como texto. Por convención, las etiquetas con el mismo nombre se agrupan. Por ejemplo, junte todas las @seeetiquetas


Descripciones de etiquetas
@autor nombre-texto
Introducido en JDK 1.0
Agrega una entrada de Autor con el texto del nombre especificado a los documentos generados cuando -authorse usa la opción. Un comentario de documentación puede contener varias @authoretiquetas. Puede especificar un nombre por @authoretiqueta o varios nombres por etiqueta. En el primer caso, el javadoccomando inserta una coma (,) y un espacio entre los nombres. 
  

{@code text }
Introducido en JDK 1.5
Equivalente a <code>{@literal}</code>.
Muestra texto en fuente de código sin interpretar el texto como marcado HTML o etiquetas Ja-vadoc anidadas. Esto le permite usar corchetes angulares regulares (<y>) en lugar de las enti-dades HTML ( &lt;y &gt;) en los comentarios de la documentación, como en los tipos de parámetros ( <Object>), desigualdades ( 3 < 4) o flechas ( <-). Por ejemplo, el texto del comentario de la documentación que se {@code A<B>C}muestra en la página HTML genera-da sin cambios como A<B>C. Esto significa que <B>no se interpreta en negrita y está en fuen-te de código. Si desea la misma funcionalidad sin la fuente del código, utilice la {@literal}etiqueta.
@deprecated texto obsoleto
Introducido en JDK 1.0
Agrega un comentario que indica que esta API ya no debe usarse (aunque puede continuar fun-cionando). El javadoccomando se deprecated-textadelanta a la descripción principal, lo coloca en cursiva y lo precede con una advertencia en negrita: Desaprobado. Esta etiqueta es válida en todos los comentarios de la documentación: descripción general, paquete, clase, interfaz, constructor, método y campo.
Orden de búsqueda para la etiqueta @see
El javadoccomando procesa una @seeetiqueta que aparece en un archivo de origen, un archivo de paquete o un archivo de descripción general. En los dos últimos archivos, debe calificar completamente el nombre que proporciona con la @seeetiqueta. En un archivo de origen, puede especificar un nombre totalmente calificado o parcialmente calificado.
El siguiente es el orden de búsqueda de la @seeetiqueta.
1.	La clase o interfaz actual.
2.	Cualquier clase e interfaz adjunta que busque primero la más cercana.
3.	Cualquier superclases y superinterfaces, buscando primero la más cercana.
4.	El paquete actual.
5.	Cualquier paquete, clase e interfaz importados, buscando en el orden de la importdeclaración.
El javadoccomando no necesariamente busca en subclases, ni buscará en otros paquetes incluso cuando su documentación se genera en la misma ejecución. Por ejemplo, si la @seeetiqueta está en la java.awt.event.KeyEventclase y se refiere a un nombre en el java.awt package, entonces el javadoccomando no busca en ese paquete a menos que esa clase lo importe.

-descripción general ruta \ nombre de archivo
Especifica que el javadoccomando debe recuperar el texto de la documentación de descrip-ción general del archivo de origen especificado por la ruta \ nombre de archivo y colocarlo en la página Descripción general (descripción general-resumen.html). La ruta \ nombre de archivo es relativa al directorio actual.
Si bien puede usar cualquier nombre que desee para el filenamevalor y colocarlo en cual-quier lugar que desee para la ruta, es típico nombrarlo overview.html y colocarlo en el árbol de origen en el directorio que contiene los directorios de paquetes más altos. En esta ubicación, no se necesita una ruta al documentar paquetes, porque la -sourcepathopción apunta a es-te archivo.
-sourcepath sourcepathlist
Especifica las rutas de búsqueda para encontrar archivos de origen al pasar los nombres de los paquetes o la -subpackagesopción al javadoccomando.
Separe varios caminos con un. punto y coma (;).
El javadoccomando busca en todos los subdirectorios de las rutas especificadas. Tenga en cuenta que esta opción no solo se utiliza para ubicar los archivos fuente que se están documen-tando, sino también para encontrar archivos fuente que no se están documentando, pero cuyos comentarios son heredados por los archivos fuente que se están documentando.
Puede usar la -sourcepathopción solo cuando pase nombres de paquetes al javadoccomando. Esto no localizará los archivos de origen pasados al javadoccomando. Para ubicar archivos de origen, cambie a ese directorio o incluya la ruta antes de cada archivo, como se muestra en Documentar una o más clases. Si omite -sourcepath, entonces el javadoccomando usa la ruta de clase para encontrar los archivos fuente (ver -classpath). El valor predeterminado -sourcepathes el valor de la ruta de clases. Si -classpathse omite y pasa los nombres de los paquetes al javadoccomando, el javadoccomando busca en el directorio y subdirectorios actuales los archivos de origen.
Cuando javadocse ejecuta sin la -linkopción y encuentra un nombre que pertenece a una clase referenciada externamente, imprime el nombre sin vínculo. Sin embargo, cuando -linkse usa la opción, el javadoccomando busca el archivo de lista de paquetes en la ubicación extdocURL especificada para ese nombre de paquete. Cuando encuentra el nombre del paquete, antepone el nombre con extdocURL .
Para que no haya enlaces rotos, toda la documentación de las referencias externas debe existir en las URL especificadas. El javadoccomando no verifica que existan estas páginas, sino solo que exista la lista de paquetes.

