**_Caja Negra para la cintura._**

|Numero	|Condicion de entrada(i)|Condicion de entrada(f)|Clase de Equivalencia valida|Clase equivalencia no valida|Proposito del Caso|Resultado Esperado|
|------|------|------|------|------|------|------|
|1|30°|250°|(-)240 <= angulo <= 240|grados menores -240° y mayores a 240°. Strings.|Determinar si el angulo de giro de la cintura que se recorrera es fisicamente posible para el brazo|Falla, el script no se ejecutara por violar las limitaciones del  en el limite superior|
|2|	(-)250°|	100°|	(-)240 <= angulo <= 240|	grados menores -240° y mayores a 240°.    Strings.|	Determinar si el angulo de giro de la cintura que se recorrera es fisicamente posible para el brazo|	Error de input, el scrip no se ejecutara por violar la limitacion en el input de primera posicion|
|3|	14°|	199°|	(-)240 <= angulo <= 240|	grados menores -240° y mayores a 240°.    Strings.|	Determinar si el angulo de giro de la cintura que se recorrera es fisicamente posible para el brazo	El script se ejecutara correctamente|
|4|	240°|	(-)240°|	(-)240 <= angulo <= 240|	grados menores -240° y mayores a 240°.    Strings.|	Determinar si el angulo de giro de la cintura que se recorrera es fisicamente posible para el brazo|	El script se ejecutara correctamente|

**_Caja Negra para el hombro._**

|Numero	|Condicion de entrada(i)|Condicion de entrada(f)|Clase de Equivalencia valida|Clase equivalencia no valida|Proposito del Caso|Resultado Esperado|
|------|------|------|------|------|------|------|
|5|	40°|	110°|	(-)120 <= angulo <= 120|	grados menores -120° y mayores a 120°.    Strings.|	Determinar que se respeten los limites de movimiento de la articulacion del hombro|	El script se ejecutara correctamente|
|6|	(-)250°|	100°|	(-)120 <= angulo <= 120|	grados menores -120° y mayores a 120°.    Strings.|	Determinar previo a ejecucion si el movimiento sera fisicante posible de realizar por el brazo mecanico.|	Error, no se ejecutara el movimiento porr violacion de limites de movimiento|
|7|	14°|	199°|	(-)120 <= angulo <= 120|	grados menores -120° y mayores a 120°.    Strings.|	Determinar previo a ejecucion si el movimiento sera fisicante posible de realizar por el brazo mecanico.|	Error, no se ejecutara el movimiento porr violacion de limites de movimiento|
|8|	240°|	(-)240°|	(-)120 <= angulo <= 120|	grados menores -120° y mayores a 120°.    Strings.|	Determinar previo a ejecucion si el movimiento sera fisicante posible de realizar por el brazo mecanico.|	Error, no se ejecutara el movimiento porr violacion de limites de movimiento|











						
