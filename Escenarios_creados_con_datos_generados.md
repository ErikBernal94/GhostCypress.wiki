| Escenario | Aleatorio | PseudoAleatorio | A priori| Tipo escenario |
| ------------- | ------------- | ---------------- |------ | ----- |
| Crear Tags, con campos vacíos  |   | | x | negativo|
| Crear Tag, con caracteres especiales en el campo nombre.  |   | | x | positivo |
| Crear tag con 190 caracteres en el campo nombre. |   | | x | positivo|
| Crear tag con 191 caracteres en el campo nombre.  |   || x | positivo|
| Crear tag con 192 caracteres en el campo nombre.  |   || x | negativo|
| Crear tag con nombre valido y color en formato hexadecimal.  | x  | | x| positivo|
| Crear tag con nombre válido y color sin formato hexadecimal.  | x  || x| negativo
| Crear tag con nombre válido y 499 caracteres en el campo descripción  | x  || x| positivo
| Crear tag con nombre válido y 500 caracteres en el campo descripción.  | x  || x| positivo
| Crear tag con nombre válido y 501 caracteres en el campo descripción.  | x  ||x | negativo
| Crear tag con nombre inválido, luego editar por nombre valido y guardar.|  x || | negativo
| Crear tag con nombre válido y caracteres especiales en el campo descripción.  | x  || x| positivo
| Crear tag con nombre válido y caracteres alfanuméricos en el campo descripción.  | x|| | positivo|
| Crear tag con nombre válido y en la sección de metadata, agregar meta título con caracteres especiales  | x||x| positivo
| Crear tag con nombre válido y en la sección de metadata, agregar meta título con caracteres alfanuméricos  |x||| positivo
| Crear tag con nombre válido y en la sección de metadata, agregar descripción con 499 caracteres.  | x  ||x | positivo
| Crear tag con nombre válido y en la sección de metadata, agregar descripción con 500 caracteres.  | x ||x | positivo
| Crear tag con nombre válido y en la sección de metadata, agregar descripción con 501 caracteres  |x  || x| negativo
| Crear tag con nombre válido y en la sección de metadata, agregar url válida  |x  ||x| positivo
| Crear tag con nombre válido y en la sección de metadata, agregar url inválida.  | x  || |negativo
| Crear tag con nombre válido y en la sección de metadata, agregar meta título con 299 caracteres.| x || x| positivo
| Crear tag con nombre válido y en la sección de metadata, agregar meta título con 300 caracteres.|x   || x| positivo
| Crear tag con nombre válido y en la sección de metadata, agregar meta título con 301 caracteres.| x  || x|negativo
| login, crear tag con twitter card que tenga metatítulo de 299 caracteres          | x |  | x | positivo |
| login, crear tag con twitter card que tenga metatítulo de 300 caracteres          | x |  | x | positivo |
| login, crear tag con twitter card que tenga metatítulo de 301 caracteres          | x |  | x | negativo |
| login, crear tag con twitter card que tenga descripción de 499 caracteres         | x |  | x | positivo |
| login, crear tag con twitter card que tenga descripción de 500 caracteres         | x |  | x | positivo |
| login, crear tag con twitter card que tenga descripción de 501 caracteres         | x |  | x | negativo |
| login, crear tag con twitter card que tenga descripción con caracteres especiales | x |  | x | positivo |
| login, crear tag con facebook card que tenga metatítulo de 299 caracteres         | x |  | x | positivo |
| login, crear tag con facebook card que tenga metatítulo de 300 caracteres         | x |  | x | positivo |
| login, crear tag con facebook card que tenga metatítulo de 301 caracteres         | x |  | x | negativo |
| login, crear tag con facebook card que tenga descripción de 499 caracteres        | x |  | x | positivo |
| login, crear tag con facebook card que tenga descripción de 500 caracteres        | x |  | x | positivo |
| login, crear tag con facebook card que tenga descripción de 501 caracteres        | x |  | x | negativo |
| login, ir a configuración, crear colaborador con email válido                     |   |  | x | positivo |
| login, ir a configuración, crear colaborador con email invalido                   | x |  |   | negativo |
| login, ir a configuración, crear colaborador con email que ya exista              |   |  | x | negativo |
| login, ir a configuración, crear colaborador con email vacío                      |   |  | x | negativo |
| login, configuración general, título con 149 caracteres                                    |   |  | x | positivo |
| login, configuración general, título con 150 caracteres                                    |   |  | x | positivo |
| login, configuración general, título con 151 caracteres                                    |   |  | x | negativo |
| login, configuración general, título con caracteres especiales                             |   |  | x | positivo |
| login, configuración general, título vacío                                                 |   |  | x | positivo |
| login, configuración general, descripción con 199 caracteres                               |   |  | x | positivo |
| login, configuración general, descripción con 200 caracteres                               |   |  | x | positivo |
| login, configuración general, descripción con 201 caracteres                               |   |  | x | negativo |
| login, configuración general, lenguaje con numeros                                         | x |  |   | positivo |
| login, configuración general, lenguaje con caracteres especiales                           |   |  | x | positivo |
| login, configuración general, lenguaje correcto                                            |   |  | x | positivo |
| login, configuración general, título metadata con caracteres especiales                    |   |  | x | positivo |
| login, configuración general, título tag vacío                                             |   |  | x | negativo |
| login, configuración general, descripción metadata 499 caracteres                          |   |  | x | positivo |
| login, configuración general, descripción metadata 500 caracteres                          |   |  | x | positivo |
| login, configuración general, descripción de metadata 501 caracteres                       |   |  | x | negativo |
| login, configuración general, social account url válida                                    |   |  |   | positivo |
| login, configuración general, social account url vacía                                     |   |  | x | positivo |
| login, configuración general, título de metadata 299 caracteres                            |   |  | x | positivo |
| login, configuración general, título de metadata 300 caracteres                            |   |  | x | positivo |
| login, configuración general, título de metadata 301 caracteres                            |   |  | x | negativo |
| login, configuración general, título de twitter de metadata 299 caracteres                 |   |  | x | positivo |
| login, configuración general, título de twitter de metadata 300 caracteres                 |   |  | x | positivo |
| login, configuración general, título de twitter de metadata 301 caracteres                 |   |  | x | negativo |
| login, configuración general, descripción de twitter de metadata 299 caracteres            |   |  | x | positivo |
| login, configuración general, descripción de twitter de metadata 300 caracteres            |   |  | x | positivo |
| login, configuración general, descripción de twitter de metadata 301 caracteres            |   |  | x | negativo |
| login, configuración general, título de facebook de metadata 299 caracteres                |   |  | x | positivo |
| login, configuración general, título de facebook de metadata 300 caracteres                |   |  | x | positivo |
| login, configuración general, título de facebook de metadata 301 caracteres                |   |  | x | negativo |
| login, configuración general, descripción de facebook de metadata 299 caracteres           |   |  | x | positivo |
| login, configuración general, descripción de twitter de metadata 300 caracteres            |   |  | x | positivo |
| login, configuración general, descripción de facebook de metadata 301 caracteres           |   |  | x | negativo |
