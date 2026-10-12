# E_travesia_1 · Cuerda a la vista

**Estado: encargo jugable en el archivo de su pueblo; independiente del diario Campaña.**

Lugar: [Umbral de la Travesía](https://github.com/javialexis06-cyber/JUEGO-ANIVERSARIO-ESPOSA/wiki/Lugar-travesia). Requiere: ninguna historia previa.

## Cómo completarlo

Acepta el encargo en Astra y escucha su inicio.

1. Habla con Lorenzo y con Mateo sobre la guía gastada de la pasarela norte.
2. Trae 3 de junco de paso cosechado y 2 fibras para torcer la cuerda nueva.
   Entrega: 3 `travesia_cosecha`, 2 `fibra`.
3. Repara algo una vez: Lorenzo dice que quien repara entiende las cuerdas.

Escucha el giro y elige una sola respuesta: Retirarla ya: la pasarela cierra una hora y queda solo la cuerda probada.; Un día las dos: el viajero con miedo cruza agarrado a la que conoce y prueba la nueva si quiere..

## Premio único

{'monedas': 120, 'objetos': {'cuerda': 2, 'travesia_semilla': 1}}

Repetir el cierre no vuelve a pagar.

## Guion completo

> **[Mateo](https://github.com/javialexis06-cyber/JUEGO-ANIVERSARIO-ESPOSA/wiki/Personaje-senda_mateo):** La guía de la pasarela norte está gastada. Aguanta, pero ya no da confianza.

`E_travesia_1.inicio.01`

> **[Lorenzo](https://github.com/javialexis06-cyber/JUEGO-ANIVERSARIO-ESPOSA/wiki/Personaje-senda_lorenzo):** Lo que no da confianza no sirve de guía. Hago una nueva.

`E_travesia_1.inicio.02`

> **[Iria](https://github.com/javialexis06-cyber/JUEGO-ANIVERSARIO-ESPOSA/wiki/Personaje-senda_iria):** Mañana temprano cruzan unos viajeros. Uno de ellos le tiene miedo al agua.

`E_travesia_1.inicio.03`

> **[Lorenzo](https://github.com/javialexis06-cyber/JUEGO-ANIVERSARIO-ESPOSA/wiki/Personaje-senda_lorenzo):** Entonces la pruebo delante de él. Necesito junco bueno y manos que tiren.

`E_travesia_1.inicio.04`

> **Narrador:** La cuerda nueva aguanta a Lorenzo, a Mateo y a ti colgados al mismo tiempo. Mateo se ríe; Lorenzo no.

`E_travesia_1.giro.01`

> **[Lorenzo](https://github.com/javialexis06-cyber/JUEGO-ANIVERSARIO-ESPOSA/wiki/Personaje-senda_lorenzo):** Aguanta. Ahora la pregunta: ¿quitamos la vieja ya o la dejamos un día al lado de la nueva?

`E_travesia_1.giro.02`

> **Narrador:** El acuerdo queda anotado en el archivo del pueblo.

`E_travesia_1.cierre.01`

> **[Lorenzo](https://github.com/javialexis06-cyber/JUEGO-ANIVERSARIO-ESPOSA/wiki/Personaje-senda_lorenzo):** Una hora cerrada es mejor que un año de miedo. Lo sé de primera mano.

`E_travesia_1.rama1.01`

> **[Iria](https://github.com/javialexis06-cyber/JUEGO-ANIVERSARIO-ESPOSA/wiki/Personaje-senda_iria):** Les aviso a los viajeros, y les cuento por qué. Eso calma.

`E_travesia_1.rama1.02`

> **Narrador:** En la tarde, el viajero que le temía al agua llega al otro lado y le da la mano a Lorenzo.

`E_travesia_1.rama1.03`

> **[Lorenzo](https://github.com/javialexis06-cyber/JUEGO-ANIVERSARIO-ESPOSA/wiki/Personaje-senda_lorenzo):** No me dio las gracias a mí. Se las dio a la cuerda. Así tiene que ser.

`E_travesia_1.rama1.04`

> **[Lorenzo](https://github.com/javialexis06-cyber/JUEGO-ANIVERSARIO-ESPOSA/wiki/Personaje-senda_lorenzo):** Que elija él con qué mano se agarra. La cuerda no apura a nadie.

`E_travesia_1.rama2.01`

> **[Mateo](https://github.com/javialexis06-cyber/JUEGO-ANIVERSARIO-ESPOSA/wiki/Personaje-senda_mateo):** A mitad del paso se cambió de cuerda. Lo vi. Ni se dio cuenta.

`E_travesia_1.rama2.02`

> **Narrador:** En la tarde, el viajero que le temía al agua llega al otro lado y le da la mano a Lorenzo.

`E_travesia_1.rama2.03`

> **[Lorenzo](https://github.com/javialexis06-cyber/JUEGO-ANIVERSARIO-ESPOSA/wiki/Personaje-senda_lorenzo):** No me dio las gracias a mí. Se las dio a la cuerda. Así tiene que ser.

`E_travesia_1.rama2.04`
