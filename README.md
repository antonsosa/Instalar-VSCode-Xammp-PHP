# Instalar-VSCode-Xammp-PHP
En este archivo muestro el proceso de isntalar VSCode-Xammp-PHP para luego trabajar con GIT y GitHub
---


## 1. Instalar Visual Studio Code (VS Code)
Ve al sitio oficial de VS Code: https://code.visualstudio.com/

---

## 2. Instalar XAMPP
Ve al sitio oficial de XAMPP: https://www.apachefriends.org/es/index.html

Ejecuta el instalador. Es posible que te aparezca una advertencia del Control de Cuentas de Usuario (UAC) de Windows; solo acéptala.

Una vez instalado, abre el Panel de Control de XAMPP.

Inicia los módulos de Apache y MySQL haciendo clic en los botones "Start" al lado de cada uno. Si todo va bien, se pondrán en verde.

---

## 3. Configurar las variables de entorno de PHP
Configurar las variables de entorno te permite ejecutar comandos de PHP desde cualquier terminal, sin necesidad de ir a la carpeta de instalación.

  Ve a la carpeta donde instalaste XAMPP, busca la subcarpeta php. La ruta completa debería ser algo como C:\xampp\php. Copia esta ruta.

  Abre el menú de inicio de Windows y busca "Editar las variables de entorno del sistema" y ábrelo.

  En la ventana de Opciones Avanzadas, haz clic en el botón "Variables de entorno...".
  
  En la sección "Variables del sistema", busca la variable llamada Path y haz doble clic sobre ella.

  Haz clic en "Nuevo" y pega la ruta que copiaste (C:\xampp\php).

  Acepta en todas las ventanas para guardar los cambios.

Abre un nuevo terminal (es importante que sea uno nuevo) y escribe php -v. Si la configuración fue exitosa, verás la versión de PHP instalada. Esto confirma que puedes ejecutar comandos de PHP desde cualquier lugar.

## Hasta aca todo listo para git y github 
