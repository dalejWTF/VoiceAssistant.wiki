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