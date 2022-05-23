| Escenario | Aleatorio | PseudoAleatorio | A priori| Tipo escenario |
| ------------- | ------------- | ---------------- |------ | ----- |
| 1. Login, sin datos |   | | x | negativo|
| 2. Login, con correo sin contraseña  |   | | x | negativo|
| 3. Login, sin correo contraseña válida  |   | | x | negativo|
| 4. Login, correo no existente formato correo  |   | x|  | negativo|
| 5. Login, correo sin formato |  x | |  | negativo|
| 6. Login, correo válido con contraseña invalida  |   | | x | negativo|
| 7. Login, correo válido con contraseña valida  |   | | x | positivo|
| 8. Login, crear post sin datos  |   | | x | negativo|
| 9. Login, crear post, solo titulo  |   |x |  | positivo|
| 10. Login, crear post, solo descripción  | x  | |  | positivo|
| 11. Login, crear post, titulo con longitud de 254  |  x | |  | positivo|
| 12. Login, crear post, titulo con longitud de 255  |   |x | | positivo|
| 13. Login, crear post, titulo con longitud de 256  |   | x|  | negativo|
| 14. Login, crear post, titulo con números  | x  | |  | negativo|
| 15. Login, crear post, titulo con caracteres especiales  |  x | |  | positivo|
| 16. Login, crear post, titulo con alfanumerico  | x   | | | positivo|
| 17. Login, crear post, descripción con números  |  x | |  | positivo|
| 18. Login, crear post, descripción con caracteres especiales  |  x | |  | positivo|
| 19. Login, crear post, descripción con alfanuméricos  |  x | |  | positivo|
| 20. Login, crear pagina sin datos |   | | x | negativo|
| 21. Login, crear page, solo titulo  |   | x |  | positivo|
| 22. Login, crear pagina, solo descripción  |   |x |  | positivo|
| 23. Login, crear página, titulo con longitud de 254  |   |x |  | positivo|
| 24. Login, crear página, titulo con longitud de 255  |   | | x | positivo|
| 25. Login, crear página, titulo con longitud de 256  |   | | x | negativo|
| 26. Login, crear pagina, titulo con números  | x  | |  | positivo|
| 27. Login, crear página, titulo con caracteres especiales  |x| |  | positivo|
| 28. Login, crear página, titulo con alfanumérico  |  x | |  | positivo|
| 29. Login, crear página, descripción con números  |  x | |  | positivo|
| 30. Login, crear página, descripción con caracteres especiales  |  x | |  | positivo|
| 31. Login, crear página, descripción con alfanuméricos  |  x | |  | positivo|
| 32. Login, members, new member, sin datos  |   | | x | negativo|
| 33. Login, members, new member, nombre con 190 caracteres  |   | x|  | positivo|
| 34. Login, members, new member, nombre con 191 caracteres  |   | x|  | positivo|
| 35. Login, members, new member, nombre con 192 caracteres  |   | x| | negativo|
| 36. Login, members, new member, email invalido  | x  | |  | negativo|
| 37. Login, members, new member, email válido |   | | x | positivo|
| 38. Login, members, new member, nombre con caracteres especiales  | x  | |  | positivo|
| 39. Login, members, new member, nombre con caracteres alfanuméricos | x |  |  | positivo|
| 40. Login, members, members, nuevo miembro con correo existente  |   | | x | negativo|
| 41. Login, members, new member, label con caracteres especiales  | x  | |  | positivo|
| 42. Login, members, new member, nota con caracteres especiales  | x  | |  | positivo|
| 43. Login, members, new member, nota con 499 caracteres  |   | x|  | positivo|
| 44. Login, members, new member, nota con 500 caracteres especiales  |   |x |  | positivo|
| 45. Login, members, new member, nota con 501 caracteres especiales  |   | x|  | negativo|
| 46. Login, members, new member, label con espacio  |  x | |  | positivo|
| 47. Login, members, new member, todos los campos validos  |   | | x | positivo|
| 48. Login, crear tag con nombre válido y en la sección de metadata, agregar descripción con caracteres especiales  | x  | | x | positivo|
| 49. login, configuración general, descripción de facebook 299 caracteres                       |   |  | x | positivo |
| 50. Login, crear con nombre válido y en la sección de metadata, agregar url con caracteres especiales.  |   | | x | negativo|
| 51. Login, crear tag con campos vacíos  |   | | x | negativo|
| 52. Login, crear tag con caracteres especiales en el campo nombre.  |   | | x | positivo |
| 53. Login, crear tag con 190 caracteres en el campo nombre. |   | | x | positivo|
| 54. Login, crear tag con 191 caracteres en el campo nombre.  |   || x | positivo|
| 55. Login, crear tag con 192 caracteres en el campo nombre.  |   || x | negativo|
| 56. Login, crear tag con nombre valido y color en formato hexadecimal.  | x  | | x| positivo|
| 57. Login, crear tag con nombre válido y color sin formato hexadecimal.  | x  || x| negativo
| 58. Login, crear tag con nombre válido y 499 caracteres en el campo descripción  | x  || x| positivo
| 59. Login, crear tag con nombre válido y 500 caracteres en el campo descripción.  | x  || x| positivo
| 60. Login, crear tag con nombre válido y 501 caracteres en el campo descripción.  | x  ||x | negativo
| 61. Login, crear tag con nombre inválido, luego editar por nombre valido y guardar.|  x || | negativo
| 62. Login, crear tag con nombre válido y caracteres especiales en el campo descripción.  | x  || x| positivo
| 63. Login, crear tag con nombre válido y caracteres alfanuméricos en el campo descripción.  | x|| | positivo|
| 64. Login, crear tag con nombre válido y en la sección de metadata, agregar meta título con caracteres especiales  | x||x| positivo
| 65. Login, crear tag con nombre válido y en la sección de metadata, agregar meta título con caracteres alfanuméricos  |x||| positivo
| 66. Login, crear tag con nombre válido y en la sección de metadata, agregar descripción con 499 caracteres.  | x  ||x | positivo
| 67. Login, crear tag con nombre válido y en la sección de metadata, agregar descripción con 500 caracteres.  | x ||x | positivo
| 68. Login, crear tag con nombre válido y en la sección de metadata, agregar descripción con 501 caracteres  |x  || x| negativo
| 69. Login, crear tag con nombre válido y en la sección de metadata, agregar url válida  |x  ||x| positivo
| 70. Login, crear tag con nombre válido y en la sección de metadata, agregar url inválida.  | x  || |negativo
| 71. Login, crear tag con nombre válido y en la sección de metadata, agregar meta título con 299 caracteres.| x || x| positivo
| 72. Login, crear tag con nombre válido y en la sección de metadata, agregar meta título con 300 caracteres.|x   || x| positivo
| 73. Login, crear tag con nombre válido y en la sección de metadata, agregar meta título con 301 caracteres.| x  || x|negativo
| 74. login, crear tag con twitter card que tenga meta título de 299 caracteres          | x |  | x | positivo |
| 75. login, crear tag con twitter card que tenga meta título de 300 caracteres          | x |  | x | positivo |
| 76. login, crear tag con twitter card que tenga meta título de 301 caracteres          | x |  | x | negativo |
| 77. login, crear tag con twitter card que tenga descripción de 499 caracteres         | x |  | x | positivo |
| 78. login, crear tag con twitter card que tenga descripción de 500 caracteres         | x |  | x | positivo |
| 79. login, crear tag con twitter card que tenga descripción de 501 caracteres         | x |  | x | negativo |
| 80. login, crear tag con twitter card que tenga descripción con caracteres especiales | x |  | x | positivo |
| 81. login, crear tag con facebook card que tenga meta título de 299 caracteres         | x |  | x | positivo |
| 82. login, crear tag con facebook card que tenga meta título de 300 caracteres         | x |  | x | positivo |
| 83. login, crear tag con facebook card que tenga meta título de 301 caracteres         | x |  | x | negativo |
| 84. login, crear tag con facebook card que tenga descripción de 499 caracteres        | x |  | x | positivo |
| 85. login, crear tag con facebook card que tenga descripción de 500 caracteres        | x |  | x | positivo |
| 86. login, crear tag con facebook card que tenga descripción de 501 caracteres        | x |  | x | negativo |
| 87. login, ir a configuración, crear colaborador con email válido                     |   |  | x | positivo |
| 88. login, ir a configuración, crear colaborador con email invalido                   | x |  |   | negativo |
| 89. login, ir a configuración, crear colaborador con email que ya exista              |   |  | x | negativo |
| 90. login, ir a configuración, crear colaborador con email vacío                      |   |  | x | negativo |
| 91. login, configuración general, título con 149 caracteres                                    |   |  | x | positivo |
| 92. login, configuración general, título con 150 caracteres                                    |   |  | x | positivo |
| 93. login, configuración general, título con 151 caracteres                                    |   |  | x | negativo |
| 94. login, configuración general, título con caracteres especiales                             |   |  | x | positivo |
| 95. login, configuración general, título vacío                                                 |   |  | x | positivo |
| 96. login, configuración general, descripción con 199 caracteres                               |   |  | x | positivo |
| 97. login, configuración general, descripción con 200 caracteres                               |   |  | x | positivo |
| 98. login, configuración general, descripción con 201 caracteres                               |   |  | x | negativo |
| 99. login, configuración general, lenguaje con números                                         | x |  |   | positivo |
| 100. login, configuración general, lenguaje con caracteres especiales                           |   |  | x | positivo |
| 101. login, configuración general, lenguaje correcto                                            |   |  | x | positivo |
| 102. login, configuración general, título metadata con caracteres especiales                    |   |  | x | positivo |
| 103. login, configuración general, título tag vacío                                             |   |  | x | negativo |
| 104. login, configuración general, descripción metadata 499 caracteres                          |   |  | x | positivo |
| 105. login, configuración general, descripción metadata 500 caracteres                          |   |  | x | positivo |
| 106. login, configuración general, descripción de metadata 501 caracteres                       |   |  | x | negativo |
| 107. login, configuración general, social account url válida                                    |   |  |   | positivo |
| 108. login, configuración general, social account url vacía                                     |   |  | x | positivo |
| 109. login, configuración general, título de metadata 299 caracteres                            |   |  | x | positivo |
| 110. login, configuración general, título de metadata 300 caracteres                            |   |  | x | positivo |
| 111. login, configuración general, título de metadata 301 caracteres                            |   |  | x | negativo |
| 112. login, configuración general, título de twitter 299 caracteres                             |   |  | x | positivo |
| 113. login, configuración general, título de twitter 300 caracteres                             |   |  | x | positivo |
| 114. login, configuración general, título de twitter 301 caracteres                             |   |  | x | negativo |
| 115. login, configuración general, descripción de twitter 299 caracteres                        |   |  | x | positivo |
| 116. login, configuración general, descripción de twitter 300 caracteres                        |   |  | x | positivo |
| 117. login, configuración general, descripción de twitter 301 caracteres                        |   |  | x | negativo |
| 118. login, configuración general, título de facebook 299 caracteres                            |   |  | x | positivo |
| 119. login, configuración general, título de facebook 300 caracteres                            |   |  | x | positivo |
| 120. login, configuración general, título de facebook 301 caracteres                            |   |  | x | negativo |
| 121. login, configuración general, descripción de twitter 300 caracteres                        |   |  | x | positivo |
| 122. login, configuración general, descripción de facebook 301 caracteres                       |   |  | x | negativo |
