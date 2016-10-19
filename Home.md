## A continuación la configuración a realizar en XAMPP:

En el archivo "php.ini" descomentar la siguiente linea de código y agregar la ruta que se indica.**

* **sendmail_path = "\"C:\xampp\sendmail\sendmail.exe\" -t"**

Comentar la siguiente(Dependiendo de la versión de XAMPP que se este utilizando aparecerá o no esta linea de código, encaso no aparezca omitir este paso)

* **;sendmail_path="C:\xampp\mailtodisk\mailtodisk.exe"**

En el archivo "sendmail.ini" indicar el servidor de correo, en este caso es el siguiente "smtp_server". Cambiar también  el puerto al que pertenezca el servidor de correo, en este caso "587".

* **smtp_server=smtp.gmail.com**
* **smtp_port=587**

Ingresar el usuario y contraseña de la cuenta de correo de la cual se enviarán lo correos.

* **auth_username=correo@dominio.com**
* **auth_password=password**
