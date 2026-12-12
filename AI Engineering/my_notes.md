Este libro es de Chip Huyen. Repositorio oficial: https://github.com/chiphuyen/aie-book

Aunque estoy leyendo el libro en inglés, tomaré mis propios apuntes en español para facilitar mi aprendizaje. Los apuntes se centrarán en los conceptos que considero importantes o que desconocía. Omitiré el contenido trivial o de relleno.

# Capítulo 1. Introducción al desarrollo de aplicaciones de IA con modelos fundacionales

## El auge de la ingeniería de IA

Un modelo de lenguaje codifica información estadística sobre uno o varios lenguajes. Esta información nos indica qué tan probable es que una palabra aparezca en un contexto determinado. Por ejemplo, ante «Mi color favorito es...», un modelo de lenguaje probablemente predeciría «azul» en lugar de «coche».

La unidad de un modelo de lenguaje es el "token" un token puede ser un caracter, una palabra o parte de una palabra, el proceso de convertir un texto original en tokens es "tokenización" en GPT 4, el promedio era que 100 tokens era igual a 75 palabras, por palabras como "can't" por ejemplo que son dos tokens, can y 't.

El conjunto de tokens que un modelo utiliza, se conoce como su vocabulario, y con un small number de tokens puedes construir muchas palabras distintas.
El dividir en tokens tiene varias ventajas, como esto ultimo que hemos dicho, o esta división en tokens ayudará al modelo a conocer expresiones que no conoce por ejemplo "I am chatgpting" detectará "i" "am" "chatgpt" "ing"y nunca ha visto chatgpting pero puede asumir lo que significa dado que entiende el token ing estadisticamente como funciona en otros contextos.

hay dos tipos de lms, autoregresivo y masked, el primero es para predecir lo que vendrá basado en contexto anterior, y el masked predecir lo que va en medio, teniendo contexto anterior y posterior.
En este libro generalmente los LMs se referirán constantemente a autoregresivos, los que solo con contexto previo intuyen lo que vendrá despues.

### supervisión autónoma
LMs es solo uno de tantos Machine Learning algorithms, el auge de estos LMs es debido a la self supervision, mientras que otros necesitan ser alimentados con data etiquetada y depurada por humano, lo cual es lento, por ejemplo enseñar a un algoritmo de deteccion de canceres miles de fotos y que un cientifico les diga, esta imagen es cancer, esta no, esta si, y estoy simplificandolo mucho, es algo lento, y caro, y muy poca gente seria capaz de alimentar esta informacion, es un conocimiento muy escaso.

Pero con la self supervision no es necesario sufrir este bottleneck, el modelo puede asumir esa informacion por su cuenta en base a textos que obtenga de x sitios, gracias a esta "comprensión" del lenguaje y vocabulario mediante tokens, un LM puede recibir una imagen de una radiografia y pedirle que detecte si hay cancer o no, sin necesidad de un cientifico ayudando, y en base a textos que encuentre en libros, blogs, lo que sea, puede "inferir" una respuesta.

## From Large Language Models to Foundation Models

LLMs en teoría solo reciben inputs via texto, pero ahora los modelos frontera ya reciben imágenes videos audios etc, por eso los modelos son mejor denominados foundation models.

Hay muchas técnicas para conseguir que un modelo genere lo que quieres, a eso se le llama prompt engineering, puedes conectar un modelo a una base de datos de reseñas de clientes y eso hará que el cliente tenga un gran contexto sobre tu empresa, a eso se le llama RAG, retrieval-augmented generation. También puedes hacer finetuning, que es entrenar el modelo en un dataset refinado por ti de high quality reseñas de productos para que tenga un contexto más refinado.

## From Foundation Models to AI Engineering

AI Engineering es el como se le llama al proceso de construir apps sobre foundation models, antes era conocido el nombre MLOps o ML Engineering. El ML Eng tradicional era desarrollar modelos de ML, AI Engineering es usar los ya existentes

## The AI Engineering Stack

"The number of new tools, techniques, models, and applications introduced every day can be overwhelming." (very true, coding has never been easier, we have never been more exhausted tho) 

Hay 3 capas en cualquier ai app stack, desarrollo de la app, del modelo y la infraestructura

## AI Engineering Versus ML Engineering

en ai engineering se usan modelos ya creados, en vez de crearlos y entrenarlos, pero deben ser bien adaptados y evaluados, consumen muchos recursos.

Como se adapta apropiadamente un modelo? prompt engineering, finetuning (se ajusta el modelo en si, es mas cmplejo y requiere datos)

### Model development

desarrollo de mdelos es lo mas asociado y parecido a lo conocido como mL engineer tradicional. Modelar y entrenar, ingeniería de datos, y optimización de inferencia. tambien se requiere evaluación que hablaremos mas adelante

### Modeling and training

Developing ML models se requiere conocimiento de ML, como clustering, regresion logistica, arboles de decisiones, etc, y entender como un modelo aprende, como el gradient descent, loss function, regularization etc.

Pero con los foundation models, esto no es un must have para hacer AI apps, aunque aun sigue siendo conocimiento importante, sobre todo para el proceso de evaluar cuando un modelo no funciona como debería.

### On the Differences Among Training, Pre-Training, Finetuning

pre training es entrenar el modelo de 0, este requiere muuuuuchos recursos, para un llm de para text completion, la cantidad de contenido que tiene que aprender, el dataset, es absurdo, y es una fasecrucial, un pequeño error puede ser un financial loss gigante

fine tuning
entrenar un modelo ya previamente entrenado, requiere menos datos, pero si más refinados, menos costoso de recursos brutos.

el pre entreno requiere mas data que el fine tuning que requiere mejor data, que a su vez requiere mas data que prompt engineering.

### Dataset engineering

en el ml tradicional, normalmente los modelos son close ended, osea los resultados que pueden dar son valores predefinidos, por ejemplo, una maquina que detecta un correo si es spam, o no spam. pero como sabemos los modelos foundation son open ended

### Inference optimization

esto es hacer los modelos mas rapidos y más baratos.

# Capítulo 2. Understanding Foundation Models

Un AI model será tan bueno como lo sea el data en el que entrene, si en su dataset no hay español, no sabrá traducir del inglés al español. 

La calidad del dataset es más importante que la cantidad en los niveles altos, un modelo entrenado con menos tokens pero de data de programaación muy refinado y de calidad, puede funcionar mejor que un modelo con mucha más data de programación pero de menor calidad, y por supuesto será más liviano.

El problema del idioma es real, se estima que el data con el que un modelo es entrenado es un 45% inglés y el resto otros idiomas, hay idiomas con menos de un 1%, lo que da lugar a alucinaciones en ciertos idiomas, pero ya que un llm es bueno traduciendo, no podríamos simplemente traducir lo que se ponga en otro idioma al inglés y ya (osea, que lo haga el llm), esto tiene el mismo problema, no entiende bien la primera petición en el idioma nativo, y la traducción puede conllevar a pérdida de información.

## Domain-Specific Models

Aunque los modelos foundation lo hacen bien en cualquier dominio, no tienen expertise en algunos dominios como por ejemplo drug discovery o cancer screening, porque no han sido muy entrenados ya que requieren datos que es improbable encontrarlos publicamente en el internet

## Modeling

Antes de entrenar un modelo, primero los devs tienen que decidir la arquitectura a seguir, cuantos parámetros debería tener.

### Arquitectura del modelo

La más conocida es la transformer arquitecture, basada en el mecanismo de atención

#### Transformer arquitecture

Esta secuencia se popularizó a raiz del sequence to sequence que implementó google en el google translate, a un alto nivel lo que hace es procesa inputs y un decodificador que genera outputs, esos inputs y outputs pues son secuencias de textos.

Era algo secuencial, sin procesar el primer input token no podrían pasar al siguiente, en traducciones largas podia tardar mucho, esto lo soluciona la arquitectura transformer con el "mecanismo de atención" que permite al modelo calcular la importancia de los diferentes input tokens, mirandolos todos al mismo tiempo.

En el corazón de la arquitectura transformer se encuentra el mecanismo de atención. En este mecanismo hay un query vector (Q), que tiene el estado en el que se encuentra el decoding step, hay un key vector (K), que representa un token anterior y por ultimo value vector (V) que representa el valor actual de unn token previo
Este mecanismo calcula cuanta atencion darle a un input token, en base al K y al Q, si sale puntuacion alta significa que el modelo usará más contenido del V de ese token.

Conforme avanzaba en este apartado, me daba cuenta de lo complejo que es, para entenderlo bien, voy a intentar hacer un resumen para dummies.
El modelo genera una Query para el token que se está procesando, compara esa query con las keys de tokens anteriores para comprobar si alguno de esos tokens tiene relacion con lo que se busca en el actual, y calcula que tokens anteriores son más relevantes, cuanto mayor sea la similitud entre K y Q mas atención recibe ese token. Y utiliza los Values de los tokens anteriores para construir la informacion que necesita.
"El perro persiguió al gato porque estaba asustado"
Cuando procese "asustado" podría darle más peso al perro que al gato, dependiendo del contexto, las famosas alucinaciones.
Los modelos son multi headed, tienen como cabezas que se encargan de ciertas tareas, por ejemplo una de relaciones entre sujetos y verbos, otras de palabras que referencian a otras palabras.
Por ejemplo Llama 2-7B tiene dimensión 4096 (cada matriz es de 4096), y tiene 32 cabezas, cada cabeza trabaja con vectores de dimensión de 128, al terminar se juntan los resultados y se aplica otra matriz de pesos (importancia) llamada output projection.

#### que determina el tamaño de un modelo
principalmente estos 4 factores:
cuantos bloques transformer tiene
tamaño de los vectores internos (model dimension)
feedforward dimension (tamaño de las capas internas del MLP)
vocabulary size, cuantos tokens diferentes conoce el modelo

otro concepto importante es el context length, la cantidad de tokens que el modelo puede tener en cuenta en una secuencia, cuanto  mas contexto, mas memoria necesita, para almacenar las keys y las values de tokens anteriores (la kV Cache)

### Model Size
El número de parámetros nos ayuda a estimar los recursos needed to train and run e model, si tiene 7 billion parameters y cada parámetro usa 2 bytes (16 bits), podemos cacular que la GPU memory necesaria para el modelo será de al menos 14 billliion bytes (14GB).

Hay modelos que son Mixture of Experts osea que tienen otra division dentro de lo que hemos explicado, de expertos, los parámetros se dividen en 8 expertos por ejemplo, y segun la tarea pues se le asigna uno o dos expertos (subset de data y vectores) a esa tarea, haciendolo más liviano.

### Scaling extrapolation
El rendimiento de un modelo depende muco de los valores de sus hiperparámetros, de hecho con modelos pequeños suelen probar varios entrenos con distintos hiperparámetros para quedarse con el que mejor performe, pero con llms, esto es muy costoso, asi que el estudio de hyperparámetros para predicir cual hará mejor trabajo se ha convertido en un subcampo muy importante.
Un parametros se aprende por el modelo en el entrenamiento, un hiperparametro es set by los devs al inicio para configurar el modelo y como este aprenderá, incluye el numero de capas, batch size, learning rate, y muchas mas cosas.
A este subcampo se le llama scaling extrapolation.

### Scaling Bottlenecks
Hasta ahora cada vez que e duplica el tamaño de un modelo, se duplica su performance, bueno no exactamente pero se entiende, pero cuanto durará esto? ya hay algunos bottlenecks a la vista, el training data y la electricity. El training data ya esta llegando a su limite, ya se sube mucha mas informacion a internet hecha por ia que por humanos, osea se va a autoalimentar la ia a si misma, lo que causa degradación.

Y luego electricidad, a este ritmo consumirán un 20% electricidad del mundo

## Post Training

Si un modelo ha sido pre trained en public data, será racista, sexista, malo, etc.
Generalmente, primero hay un finetuning supervisado,  y un finetuning de preferencias que normalmente se hace para que de outputs mas alineados con humanos. En resumen pre training es para conseguir la mejor performance dados x tokens y peso de modelo, y el post training es para que esa resupuesta sea legible por humanos.

### Finetuning supervisado
modelos pre-entrenados normalmente intentan completar un texto en vez de conversar, "how to make a pizza" no queremos que continue con "made without oven" queremos que nos responda como hacer una pizza. esto lo hace un humano en post training

### preference finetuning
ell objetivode esto es hacer que la ia se comporte, aunque es algo ambiguo, diferente gente piensa de diferentes formas.
esto se hace con modelo de rewards, que premia a los llms cuando responden algo humanamente correcto.

## Sampling

Los outputs que recibimos del modelo, cumplen ciertas plantillas, y hay algunas estrategias como temperature, top-k y top-p

### Temperature

Sirve para dar respuestas más creativas, en vez de my favorite color is... red, my favorite color is the color of your eyes, siendo the una palabra con un 0.2% de continuar la frase, ha prevalecido.

### Top K
Reduce la carga de computacion sin sacrificar mucho la diversidad de las respiestas, simplemete si no entiendo mal da más o menos posibilidad de que salgan palabras menos probables a gusto del dev

## The Probabilistic Nature of AI

AI es probabilistica, es decir, si piensa que 70% españa es el mejor pais para vivir, y 30% italia, dirá 7/10 veces españa y 3/10 veces italia. Lo contrario a probabilista es determinista, la respuesta es la misma siempre sin variaciones aleatorias. Esta probabilistica puede causar alucinaciones.

Las alucionaciones se analizaron y un estudio dice que la mayoria son causadas por datos falsos que han aprendido, aunque son improbables, a veces los usan, por ejemplo, quien es daniel maestre yepes? ... un astronauta, y siendo ese su primer output token, como hemos aprendido, esto lo reutiliza en el contexto e intenta explicar todo a continuacion suponiendo que esto es verdad.