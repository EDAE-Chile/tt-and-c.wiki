# 👩‍💻 Programación embebida
Para poder crear sistemas de telemetría, rastreo o telecomunicaciones de cohetes 🚀, primero se requiere conocimiento de programación embebida. La programación embebida es una sub-disciplina de la programación que se enfoca en un tipo específico de computadores, los sistemas embebidos:

> Un **sistema embebido** es un computador de propósito especial, diseñado para cumplir una o más funciones específicas, generalmente bajo fuertes restricciones sobre los recursos disponibles y cómo estos se programan.

Cursos como Introducción a la Programación o Programación Avanzada tienen un enfoque en computación de uso general, creando programas que corren sobre computadores modernos con mucha memoria y capacidad de procesamiento. Esto significa que en la práctica podemos no preocuparnos de muchos detalles de "bajo nivel" sobre como exactamente el computador está ejecutando nuestro programa, mientras el programa se ejecute.

Los sistemas embebidos suelen ser computadores **mucho más modestos**, generalmente estando basados en microcontroladores: pequeños circuitos integrados que incluyen un procesador (usualmente uno o dos núcleos muy lentos), memoria (usualmente menos de 1 MB) y pines de entrada y de salida programables.

<p align="center">
    <img src="https://user-images.githubusercontent.com/4694408/171780217-ca1fdf2e-1d65-4e00-a56c-b24164b53079.png" alt="Un Raspberry Pi Pico, un microcontrolador muy popular" />
</p>

> El [Raspberry Pi Pico](https://www.raspberrypi.com/products/raspberry-pi-pico/), un microcontrolador moderno que tiene dos núcleos de muy bajo consumo de energía, 264 kB de RAM y 16 MB de memoria interna.

La gran ventaja de usar sistemas embebidos es que tienen un consumo de batería mucho menor (usualmente uno o dos órdenes de magnitud menos corriente) y permiten tener un control fino de todos los aspectos del computador. Esto hace esta clase de dispositivos el estándar en la industria aeroespacial y más generalmente la electrónica.

Sin embargo, programar esta clase de computadores requiere ser extremadamente cuidadosos con los recursos que se tienen, por lo que general se opta por trabajar con lenguajes de bajo nivel como C o C++, que permiten manejar la memoria del microcontrolador de forma manual. Alrededor de estos lenguajes se han desarrollado herramientas para facilitar el desarrollo en este tipo de dispositivos, como [PlatformIO](https://platformio.org/) o su hermano más popular, [Arduino](https://www.arduino.cc/).

Estos lenguajes son poderosos, pero también son complejos de leer y escribir, y hacen extremadamente fácil cometer errores sutiles que no son detectados hasta después de un lanzamiento:

![La explosión del Ariane 5](https://hackaday.com/wp-content/uploads/2016/06/explosion_of_first_ariane_5_flight_june_4_1996_blog_featured.jpg)
> La [explosión](https://hackaday.com/2016/06/30/fail-of-the-week-in-1996-the-7-billion-dollar-overflow/) del cohete [Ariane 5](https://es.wikipedia.org/wiki/Ariane_5) de NASA ocurrió debido a un sutil bug denominado _integer overflow_ que aparece al almacenar números enteros en bloques demasiado pequeños de memoria, lo que enfatiza la importancia de considerar aspectos de bajo nivel del código escrito en este tipo de contextos.

Existe una nueva generación de lenguajes de programación para sistemas embebidos, que enfatizan en el manejo seguro de memoria e incluyen funcionalidad moderna como librerías, haciéndolos significativamente más fáciles de usar, como [Rust 🦀](https://www.rust-lang.org/es/). Sin embargo, esta clase de lenguajes todavía no han alcanzado masa crítica en la industria aeroespacial, dada la cantidad de código antiguo en existencia y la poca madurez de estos lenguajes.

Por lo general, aprender cualquiera de estos lenguajes (C, C++, Rust, etc.) no basta por sí solo para programar sistemas embebidos, sino que también se requiere conocimiento sobre el microcontrolador y las librerías disponibles para interactuar con este. Lo mismo aplica al resto de sensores, actuadores o componentes en un cohete.

Por esta razón es que se han creado librerías como [Arduino](https://www.arduino.cc/) en el caso de C++, o [Embedded HAL](https://github.com/rust-embedded/embedded-hal) en el caso de Rust. Estas librerías permiten abstraer mucho de los detalles específicos de cada microcontrolador, permitiendo utilizar el mismo conjunto de funciones y herramientas para programar cualquier sistema embebido para los que tengan soporte.

## 📚 Recursos útiles

Esta es una lista de recursos curada para aprender C, C++ y Rust, respectivamente. Hasta ahora hay pocos recursos en español o específicos a la programación embebida (salvo por Rust).

Aunque el código actual usa C++ con Arduino, una buena opción es primero aprender C y luego aprender la funcionalidad adicional que C++ agrega. Igualmente, si bien no empleamos Rust 🦀 todavía, es una buena opción que podemos considerar a futuro, dado que suele ser más amigable que C y C++. De todas formas, es una buena idea entender la diferencia entre los tres lenguajes y que caracteriza a cada uno.

### ![C](https://img.shields.io/badge/c-%2300599C.svg?style=for-the-badge&logo=c&logoColor=white)

C es para todo propósito la [lengua franca](https://es.wikipedia.org/wiki/Lengua_franca) de la programación: es un lenguaje pequeño, autocontenido y que provee poca abstracción a cómo funciona un computador. Por esta razón, es el lenguaje más utilizado en programación embebida, con una larga historia desde 1972 y siendo soportado por prácticamente todos los microcontroladores en existencia.

* [🎥 C in 100 Seconds](https://www.youtube.com/watch?v=U3aXWizDbQ4) (🇺🇸): Una introducción de alto nivel en 100 segundos al lenguaje.
* [📕 Modern C](https://hal.inria.fr/hal-02383654/document) (🇺🇸): Un libro introductorio al lenguaje C, con especial énfasis a buenas prácticas modernas. Es un libro bastante popular y amigable, que te enseña a evitar bugs comunes.
* [📗 The C Programming Language](https://math.ecnu.edu.cn/~jypan/Teaching/ParaComp/books/The%20C%20Programming%20Language%202nd.pdf) (🇺🇸): El libro clásico sobre C, escrito en 1978 y luego actualizado en 1988. Es considerado una de las referencias más importantes sobre el lenguaje (siendo apodado "K&R" por las iniciales de sus autores), a pesar de que no incluye los significativos cambios al lenguaje desde entonces. Solo es recomendable como una referencia más avanzada.
* [🔗 Learn C](https://www.learn-c.org/) (🇺🇸): Una introducción rápida y amigable al lenguaje, basada en ejercicios online que muestran prácticas modernas.
* [🔗 Awesome C](https://github.com/oz123/awesome-c) (🇺🇸): Una lista curada de recursos, librerías y cosas útiles para C.
* [🎥 CS50 Lecture 1](https://www.youtube.com/watch?v=URrzmoIyqLw) (🇺🇸): Una clase de [CS50](https://cs50.harvard.edu/x/2022/), el curso introductorio de ciencias de la computación de Harvard, que introduce la programación en C.
* [🎥 CS50 Lecture 2](https://youtu.be/v_luodP_mfE) (🇺🇸): La clase siguiente del mismo curso, que introduce funcionalidad más avanzada en C, especialmente arreglos y el uso de herramientas para compilar código como `clang`. 
* [🎥 CS50 Lecture 4](https://youtu.be/nvO1sq_b_zI) (🇺🇸): La última clase de C en el curso, que introduce el manejo de memoria manual mediante punteros usando las funciones `malloc` y `free`.
* [🎥 Intro a C](https://github.com/DCCentral-de-Apuntes/intro-C) (🇨🇱): Un taller amigable de C creado para los cursos del Departamento de Ciencia de la Computación de la Escuela.

### ![C++](https://img.shields.io/badge/c++-%2300599C.svg?style=for-the-badge&logo=c%2B%2B&logoColor=white)
C++ es prácticamente una extensión de C, incorporando mucha funcionalidad adicional que no está en C, como clases, objetos, excepciones, entre otras cosas. Esto lo hace más conveniente para implementar cierta clase de programas complejos, con el costo de agregar complejidad en el lenguaje en sí mismo, y estar soportado por un número más pequeño de controladores. Existen muchos frameworks que utilizan C++ para la programación embebida, como [Arduino](https://www.arduino.cc/).

El [código actual](https://github.com/EDAE-Chile/control) del subsistema de Telemetría, Rastreo y Control (TT&T) del cohete está escrito en C++, usando [PlatformIO](https://platformio.org/) como entorno de desarrollo y Arduino como librería para facilitar la programación de circuitos.

* [🎥 C++ in 100 Seconds](https://www.youtube.com/watch?v=MNeX4EGtR5Y) (🇺🇸): Una introducción de alto nivel en 100 segundos a C++.
* [📄 C++ Beginner's Guide](https://hackingcpp.com/cpp/beginners_guide.html) (🇺🇸): Una guía completa de C++ que asume solo conocimiento básico de programación. No incluye programación embebida, pero es una buena introducción general al lenguaje.
* [📄 Learn C++ in Y minutes](https://learnxinyminutes.com/docs/c++/) (🇺🇸): Una resumen rápido de conceptos de C++, especialmente para personas que ya tienen experiencia programando en C u otro lenguaje de bajo nivel. Es una buena referencia para revisar cosas rápidamente.
* [📄 A Transition Guide: Python to C++](https://personal.denison.edu/~krone/cs173/files/PythontoC++.pdf) (🇺🇸): Una guía sobre la cómo pasar de programar en Python a programar en C++. Es útil para evitar problemas comunes que se tienen al pasar un lenguaje de alto nivel a un lenguaje de bajo nivel y entender _por qué_ los lenguajes de bajo nivel son importantes (Python en sí mismo está escrito en C++).
* [🎥 C++ Programming Course](https://www.youtube.com/watch?v=8jLOx1hD3_o&t=20s) (🇺🇸): Un video todo en uno de YouTube que enseña C++ desde principante a avanzado en 31 horas. En la práctica es improbable que utilicemos cosas de más allá del capítulo 12.

### ![Rust](https://img.shields.io/badge/rust-%23000000.svg?style=for-the-badge&logo=rust&logoColor=white)

[Rust 🦀](https://www.rust-lang.org/es/) es un lenguaje moderno para programación de sistemas, diseñado con un fuerte enfoque en la escritura de código seguro, eficiente y mantenible. Fue creado principalmente para reemplazar lenguajes como C, incorporando funcionalidad que evita la clase más frecuente de errores en lenguajes como C, los errores de seguridad de memoria (como el que causó la explosión del Ariane 5), al mismo tiempo que incorpora funcionalidad de "alto nivel" que hace más cómodo programar.

Si bien Rust requiere considerable aprendizaje inicial, tiene un ecosistema y comunidad extremadamente amigables, parte de la razón por la que ha ganado el primer lugar como el [lenguaje de programación más amado entre programadores](https://insights.stackoverflow.com/survey/2021#most-loved-dreaded-and-wanted-language-love-dread) 6 años seguidos. 

* [🎥 Rust in 100 Seconds](https://www.youtube.com/watch?v=5C_HPTJg5ek) (🇺🇸): Una introducción en 100 segundos sobre qué es Rust y cuáles son sus ventajas.
* [📘 The Rust Programming Language](https://doc.rust-lang.org/book/#the-rust-programming-language) (🇺🇸): El libro de facto para aprender Rust, creado por la comunidad y actualizado continuamente con funcionalidad de las nuevas versiones del lenguaje.
* [🏃‍♀️ Rustlings](https://github.com/rust-lang/rustlings/) (🇺🇸): Una colección de pequeños ejercicios guiados para aprender a usar Rust.
* [📄 A half-hour to learn Rust](https://fasterthanli.me/articles/a-half-hour-to-learn-rust) (🇺🇸): Un artículo que explica los principales conceptos detrás de Rust a partir de pequeños pedazos de código, con tal de aprender a leer Rust rápidamente.
* [📕 The Discovery Book](https://docs.rust-embedded.org/discovery/microbit/) (🇺🇸): Un libro que introduce la programación de sistemas embebidos para personas que ya saben algo de Rust, sin asumir conocimiento sobre electrónica.
* [📙 The Embedded Rust Book](https://docs.rust-embedded.org/book/) (🇺🇸): Un libro comprehensiva sobre programación de sistemas embebidos usando Rust, dirigida a personas con algo de experiencia en sistemas embebidos y Rust.