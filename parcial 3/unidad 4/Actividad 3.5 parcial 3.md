
## **DNS**

**Definición:**
El DNS es como la agenda de contactos de Internet. Nosotros escribimos un nombre fácil, como google.com, y el DNS lo convierte en el número (dirección IP) que las computadoras usan para encontrar esa página.

**Ventajas:**
- Podemos usar nombres fáciles de recordar en lugar de números.
- Funciona en muchos servidores repartidos por el mundo, así aguanta a millones de usuarios.
- Guarda en memoria (caché) las búsquedas recientes, así las páginas cargan más rápido.
- Si la página cambia de dirección IP, su nombre sigue funcionando igual.

**Desventajas:**
- Puede sufrir ataques que engañan o saturan el sistema.
- Las consultas normalmente no van cifradas, así que otros podrían verlas.
- Cuando se hace un cambio, tarda un tiempo en actualizarse en todo el mundo.
- Si el DNS falla, las páginas no cargan aunque Internet funcione.

## **HTTP**

**Definición:**
HTTP es el conjunto de reglas que usan el navegador y el servidor para "platicar" y enviar páginas web. Es como mandar una carta sin sobre: llega, pero cualquiera puede leerla. Usa el puerto 80.

**Ventajas:**
- Es sencillo y rápido.
- No necesita certificado de seguridad.
- Sirve bien para redes internas o pruebas.

**Desventajas:**
- La información viaja sin protección (texto plano).
- Alguien podría interceptar y leer los datos.
- El navegador muestra el aviso "No seguro".

## **HTTPS**

**Definición:**
HTTPS es lo mismo que HTTP, pero con seguridad. La información viaja cifrada (como una carta en un sobre cerrado con candado) y un certificado confirma que la página es realmente quien dice ser. Usa el puerto 443.

**Ventajas:**
- Protege datos importantes como contraseñas y tarjetas.
- Asegura que la información no sea modificada y que la página sea auténtica.
- Da más confianza (aparece el candado 🔒) y ayuda a salir mejor en Google.

**Desventajas:**
- Hay que conseguir y renovar certificados.
- Es un poco más difícil de configurar.
- Usa un poco más de procesamiento.

## **Diferencias entre HTTP y HTTPS**

**Seguridad:** HTTP no cifra la información; HTTPS sí la cifra con SSL/TLS.

**Puerto:** HTTP usa el puerto 80; HTTPS usa el 443.

**Certificado:** HTTP no lo necesita; HTTPS sí.

**URL:** HTTP empieza con http://; HTTPS empieza con https:// y muestra un candado 🔒.

**Uso:** HTTP se usa para contenido público sencillo; HTTPS para inicios de sesión, pagos y casi todos los sitios actuales.
