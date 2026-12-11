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