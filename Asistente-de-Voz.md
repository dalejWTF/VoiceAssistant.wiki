# Asistente de Voz para Consulta de Base de Datos
Los asistentes virtuales son programas cuya interfaz de uso es el reconocimiento y procesamiento de la voz del usuario, de forma que el asistente “comprende” lo que el usuario le está solicitando (lenguaje natural) y ejecuta la acción, siempre y cuando esta se encuentre dentro de sus posibilidades. “Un asistente virtual es una interfaz web que permite al usuario recibir respuestas a una pregunta, y que se va alimentando de información gracias a un sistema de Machine Learning”, explica [Peter Ostroske (2018)](https://www.entrepreneur.com/article/308140) . Uno de los usos típicos es el dictado por voz para una búsqueda en la web, de esta manera, a medida que hacemos consulta de cualquier tema, este nos devolverá sugerencias para temas parecidos sobre lo que hemos estado consultando con anterioridad, haciendo de este uno de los medios de solución más prometedores, alcanzando una respuesta de 9 de cada 10 casos, de esta manera, logrando un alto grado de satisfacción del usuario.

## ¿Qué es un Asistente de Voz?

Tiene sus orígenes en un proyecto de inteligencia militar artificial llamada CALO, por sus siglas en inglés ["cognitive assistant that learns and organizes”](http://www2.technologyreview.com/news/412191/tr10-intelligent-software-assistant/), que significa asistente cognitivo que aprende y organiza; más tarde, en la década de 1990, la tecnología de reconocimiento de voz digital se convirtió en una característica de las computadoras personales pues hasta la actualidad se lo considera como un método de interacción o asistente virtual que se utiliza especialmente en las aplicaciones de mensajería instantánea o en otras aplicaciones de voz, por ejemplo con Amazon Alexa en el dispositivo Amazon Echo, o Siri en un iPhone. “El lenguaje natural es la nueva interfaz de usuario, los bots son las nuevas apps y los asistentes virtuales las nuevas meta-apps" aseguraba el Presidente de Microsoft, [Satya Nadella, en la conferencia Build 2016 ](https://www.elmundo.es/tecnologia/2016/03/31/56fc569ee2704efe758b45ed.html).

## Desarrollo del Proyecto

Para el desarrollo de este proyecto utilizaremos [C# (C Sharp)](https://docs.microsoft.com/en-us/dotnet/csharp/tour-of-csharp/index) como lenguaje de programación en [Visual Studio](https://visualstudio.microsoft.com/free-developer-offers/); que ahí encontraremos las librerías necesarias para el desarrollo del programa.
Entre las librerías principales para el desarrollo utilizaremos:

***

### [Thread Class](https://docs.microsoft.com/en-us/dotnet/api/system.threading.thread?view=netframework-4.7.2)
Esta clase crea y controla un hilo, establece prioridad y obtiene su estado. Al iniciar un proceso, el CLR (“Common Language Runtime”) crea automáticamente un solo hilo de primer plano para ejecutar el código de la aplicación. Con esta clase podemos crear uno o más hilos para ejecutar una parte del código asociado con el proceso que se está ejecutando en primer plano.
### [Microsoft Azure API](https://docs.microsoft.com/en-us/azure/)
Es un API de pago que permite a desarrolladores crear variedad de aplicaciones con funciones cognitivas como: hablar, ver, escuchar, comprender, etc. Sin la necesidad de tener conocimientos en inteligencia artificial o ciencia de datos.
### [SpeechSynthesizer Class](https://docs.microsoft.com/en-us/dotnet/api/system.speech.synthesis.speechsynthesizer?view=netframework-4.7.2)
Proporciona el uso de un motor de voz instalado en el sistema. Al crear un objeto de esta clase podemos realizar las operaciones de lectura necesarias dentro del proyecto; con funciones de leer, pausar, reanudar y parar las lecturas. 
### [Globalization Class](https://docs.microsoft.com/en-us/dotnet/api/system.globalization.cultureinfo?view=netframework-4.7.2)
Contienen clases que definen información relacionada como la cultura, idioma del país o región, calendario, moneda, fechas, números, etc. 
### [Linq Class](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/linq/introduction-to-linq-queries)
Es la clase que representa un conjunto de tecnologías basadas en la integración de capacidades de consulta directamente en el lenguaje C#.

### [MySql.Data.MySqlClient](https://dev.mysql.com/doc/refman/5.7/en/introduction.html) 
Clase con la cual podemos usar métodos para conexiones con base de datos locales. 

***

Dentro de la aplicación no solo se hizo una búsqueda local de bases de datos, sino que también se implementó búsquedas en línea para hacer de la experiencia final del usuario agradable y entretenida.

***
[[https://github.com/dalejWTF/VoiceAssistant/blob/master/Capturas/UI_webSearch.png|width=50]]

El asistente de voz es capaz de responder preguntas básicas y/o hacer búsquedas en la web.
Al momento de encontrar resultados en base lo preguntado, las enlista y procede a leerlas si el usuario lo desea.
Las operaciones que el usuario puede hacer con este UI son:
* Búsqueda Web con reconocimiento de voz.
* Escritura manual de la búsqueda que se requiera hacer.
* Leer los resultados de la búsqueda.
* Pausar/Reanudar la lectura.
* Detener completamente la lectura.
* Leer fragmentos de texto que el usuario haya seleccionado.

***

[[https://github.com/dalejWTF/VoiceAssistant/blob/master/Capturas/UI_localSearch.png|width=50]]

Al igual que el asisten en línea, el asistente de voz local es capaz de responder preguntas básicas. Al momento de hacer búsquedas locales, el asistente es capaz de filtrar búsquedas en base de las necesidades el usuario. Dentro de esta interfaz, los resultados que se devuelve de la base de datos son enlistados en un TextBox y en un ListBox. dependiendo del tipo de lectura que prefiera el usuario se podrá leer "X" elementos de la consulta realizada.
Las operaciones que se puede realizar en esta interfaz son:
* Búsqueda local con reconocimiento de voz.
* Escritura de la sentencia SQL manual.
* Leer los resultados de la búsqueda.
* Pausar/Reanudar la lectura.
* Detener completamente la lectura.
* Leer fragmentos de texto que el usuario haya seleccionado.


***

Entre lo más relevante del código esta el reconocimiento de voz, para esto se necesita una key que se la puede conseguir en la [página oficial de Microsoft Azure](https://azure.microsoft.com/es-es). 

```csharp
using Microsoft.CognitiveServices.Speech;

var config = SpeechConfig.FromSubscription("YourSubscriptionKey", "YourServiceRegion");
var recognizer = new SpeechRecognizer(config);
await RecognizeSpeechAsync(recognizer);

```

```csharp
public static async Task RecognizeSpeechAsync(SpeechRecognizer recognizer)
{
    var result = await recognizer.RecognizeOnceAsync();
    if (result.Reason == ResultReason.RecognizedSpeech)
    {
        //Some code here
    }
}
```
Lo interesante de usar este tipo de métodos es la palabra reservada "async", lo que indica es que este método se quiere sincronizar con métodos que se ejecutarán de forma asíncrona, mientras que la palabra clave "await" es la que permite que un método que ha llamado a otro método asíncrono se espere a que dicho método asíncrono termine. 

Para declarar un método que pueda ser llamado de forma asíncrona, lo único que debemos hacer es devolver un Task o Task<T> desde este método; con esto lo que logramos hacer  son tareas paralelas para evitar el uso de CPU y memoria de manera exagerada.

***

## Resultados

* [[https://github.com/dalejWTF/VoiceAssistant/blob/master/Capturas/rendimiento.png|width=50]]

Como podemos observar en la figura, durante la ejecución del programa los usuarios no han experimentado ningún tipo de interrupciones o fallos durante el uso. El número de instrucciones que requirieron los usuarios durante el proceso no eran superiores a diez. 
En cuanto al uso de componentes, el programa no requería de grandes cantidades.

* [[https://github.com/dalejWTF/VoiceAssistant/blob/master/Capturas/usoComponentes.png|width=50]]

Aqui podemos observar que el uso de la memoria al arrancar el programa llega a 80mb hasta que termina de cargar toda la información, si se usa el programa mientras termina de cargar, el uso de memoria aumenta hasta terminar la carga necesaria. Al terminar de cargar la información predefinida requerida, el uso de memoria no aumenta de 83mb.
El procesador al arrancar requiere un poco más de potencia para lograr precargar la información requerida con rapidez, al tener métodos asíncronos podemos ejecutar operaciones mientras cargaba la información sin sobre exigir al procesador y dando una eficiencia considerable al momento de su uso.

Esta aplicación al ser usada con Azure hemos podido notar una mejora en el rendimiento, al contrario de realizar con diccionarios locales que tardan demasiado al cargarse y demoran al hacer comparaciones.

Azure nos ofrece un resultado demasiado bueno con el reconocimiento de voz, lo cual nos ayuda bastante al realizar este tipo de programas, al mismo tiempo que ofrece una búsqueda selecta de información para que el usuario final esté más seguro sobre lo que está leyendo.
Los procesos de lectura son entendibles y fácil de captar las instrucciones que el programa realiza; al mismo tiempo que con los iconos que tiene, hace de la interfaz un programa muy amigable para el usuario final.

***
## Mejoras
* Las mejoras van acorde a las licencias, al tener licencias gratuitas y de prueba no podemos expandir demasiado sobre todo con temas de lenguaje, que es la limitante más grande en nuestro entorno, por el hecho de que nuestra sociedad habla en español y el porcentaje de personas que hablan inglés es reducido.
* Realizar pruebas con variedad de base de datos, ya que es intuitivo sobre diferentes tipos de signos (como el dólar), que hace de su lectura eficiente y de mayor entendimiento para el usuario final.
* Reducir el tiempo de reconocimiento de voz, al estar en un ambiente con ruido moderado, el reconocimiento de voz tiende a fallar un poco y no devolver un resultado esperado.


## Resultados
El uso de asistentes de voz ha sido algo nuevo y entretenido para varias personas que usaron este método de búsquedas. Al cambiar la rutina, los usuarios disfrutaron de un modo de búsqueda diferente y amigable, con una experiencia nueva y entretenida.
El cuanto al rendimiento es bueno y no presenta ningún tipo de falencia, excepto al no tener una conexión de internet, la cual es fundamental al hacer uso del reconocimiento de voz para las instrucciones a realizar por el programa.
