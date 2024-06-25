# Especificaciones 
En esta práctica, hemos creado una aplicación de chat en la que múltiples usuarios pueden comunicarse a través del navegador. Para ello, hemos desarrollado un servidor con Node.js, al que se conectan varios clientes desde diferentes navegadores o ventanas del mismo navegador.

Características del chat:

Conexión y Desconexión: Al conectar o desconectar un usuario, se anuncia al resto de usuarios.
Intercambio de Datos: Usamos la biblioteca socket.io para el intercambio de datos entre el servidor y los clientes.
Mensajes: Un mensaje es visible para todos los usuarios, excepto cuando se usan comandos especiales.
Comandos especiales:

/help: Muestra una lista con todos los comandos soportados.
/list: Devuelve el número de usuarios conectados.
/hello: El servidor envía un saludo.
/date: Devuelve la fecha actual.

# Cliente
Obtenemos los elementos de la interfaz y declaramos las variables necesarias. El usuario puede introducir su apodo (nick) y enviar mensajes utilizando ese nombre.

# Front-End
Formado por los archivos "Chat.css" y "Chat.html"

# Autor
Muhamad Sidi Mohamed 