# Taller 6 · Unificación paso a paso

Número de control: 22100168
Equipo: 12

## Paso 2 · Trazar a mano

| # | ¿Unifican? | Ligaduras, o la regla que lo impide |
|---|---|---|
| 1 |     Si     | Id = 'EMB-1', P = 5000, T = general|
| 2 |     No     |Regla 3: mismo nombre (cotizacion), pero distinta cantidad de argumentos (2 contra 3). |
| 3 |     Si       |X = a, R = [b, c] |
| 4 |     No       |Reglas 3 y 4: [X, Y] exige una lista de exactamente 2 elementos y [a, b, c] tiene 3. |
| 5 |     Si       |Colombia = colombia (colombia es una constante por ir en minúscula; Colombia es variable por iniciar en mayúscula). |
| 6 |     No       |Reglas 2 y 1: en el primer argumento X se liga a a; en el segundo, X (ya ligada a a) no puede unificar con la constante b. |
| 7 |     Si       |X = a, Y = a (en el primer argumento X se liga a Y; en el segundo Y se liga a a, por lo que ambas valen a). |
| 8 |     Si       |Id = 'EMB-2', T = 950150 (_ unifica con 950150 sin guardar ligadura). |
| 9 |     No       | Reglas 2 y 1: dentro de cotizacion, T se liga a 1 en el primer argumento y luego falla al intentar unificar 1 con 2.|
| 10 |    No       | Regla 4: [C | R] requiere al menos un elemento (cabeza y cola), mientras que [] es la lista vacía.|

## Paso 4 · El trazo

`?- aplica_descuento(8000, descuento(8000, 5, mas_de)).`

Primera cláusula que intenta:
Prolog intenta unificar la consulta con la cabeza aplica_descuento(Peso, descuento(U, _, a_partir_de)).
Qué pasa en su cabeza:

La unificación de la cabeza falla de inmediato; Prolog ni siquiera evalúa el cuerpo (Peso >= U), deshace las ligaduras y pasa a la siguiente cláusula.

Segunda cláusula:
Prolog intenta unificar la consulta con la cabeza aplica_descuento(Peso, descuento(U, _, mas_de)).

Qué pasa en su cabeza y en su cuerpo:
Peso se liga a 8000, U se liga a 8000, _ unifica con 5 y mas_de unifica consigo mismo. La cabeza tiene éxito.
Prolog pasa a evaluar el cuerpo: Peso > U, es decir 8000 > 8000, lo cual evalúa a falso.

Respuesta final de Prolog:
Como no existen más cláusulas para aplica_descuento/2, la consulta completa falla y Prolog devuelve false..
