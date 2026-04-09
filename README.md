# Pokédex Angular
Es una aplicación angular, creada por el desarrollador Keiler Mora, que simula un pokex y esta aplicación donde puede ser vista en vivo a traves del enlace https://keilermora.github.io/pokedex-angular/.
El proyecto fue desarrollado usando la librería de JavaScript [Angular](https://angular.io/) para crear la interfaz de usuario, en comunicación con la Api RESTful [PokéAPI](https://pokeapi.co/).


# Requisitos mínimos
1. [Nodejs](https://nodejs.org/en/download/)
2. [AngularCLI](https://angular.io/guide/setup-local)
3. [Git](https://git-scm.com/downloads) *opcional
4. [Visual Studio Code](https://code.visualstudio.com/download) *opcional

# Instalar & Ejecutar
1. Descargar el codigo fuente del proyecto de la carpeta **"sistemas-distribuidos\poke-dex-lab\source\pokedex-angular\pokedex-angular.zip"**
2. Descomprime el archivo **pokedex-angular.zip**
3. Luego de descomprimir el archivo, si estás usando sistema operativo Windows, ejecuta las siguientes teclas **"WIN + R"** y colocar el comando **"CMD"**
4. Dentro de la consola ejecuta el comando
		
        cd "sistemas-distribuidos\poke-dex-lab\source\pokedex-angular\"
5. Luego instala las dependencias del proyecto con el siguiente comando:
		
        npm install
6. Ejecuta el proyecto usando el comando:
    
        npm start
7. Abre cualquier navegador web y navega en la url http://localhost:4200/
	

# Instalar & desplegar
1. Descargar el codigo fuente del proyecto de la carpeta **"sistemas-distribuidos\poke-dex-lab\source\pokedex-angular\pokedex-angular.zip"**
2. Descomprime el archivo **pokedex-angular.zip**
3. Luego de descomprimir el archivo, si estás usando sistema operativo Windows, ejecuta las siguientes teclas **"WIN + R"** y colocar el comando **"CMD"**
4. Dentro de la consola ejecuta el comando
		
        cd "sistemas-distribuidos\poke-dex-lab\source\pokedex-angular\"
5. Luego instala las dependencias del proyecto con el siguiente comando:
		
        npm install
6. Crea la carpeta de despliegue usando el comando:
    
        npm run build
7. Al finalizar la ejecución del comando anterior, se creará dentro de la carpeta **\pokedex-angular** una subcarpeta llamada **dist\pokedex-angular**	
8. Todo el contenido de la subcarpeta **dist\pokedex-angular** está lista para ser desplegada a cualquier server.

## Referencias
[Keiler Mora](https://github.com/keilermora)

--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

PokeDex - Despliegue en la Nube
Obtención del código fuente

Para comenzar el proyecto, utilicé el repositorio base proporcionado por el docente. Primero cloné el repositorio en mi equipo con el siguiente comando:

git clone https://github.com/rcuello/ac4dem1a.git

Luego accedí a la carpeta específica donde se encontraba el proyecto de la PokeDex:

cd ac4dem1a/sistemas-distribuidos/poke-dex-lab

Después de esto, eliminé el historial de Git del repositorio original para poder trabajar sobre uno propio:

rm -rf .git

Posteriormente inicialicé un nuevo repositorio, agregué los archivos y realicé el primer commit:

git init
git add .
git commit -m "Primer commit pokedex"

Finalmente, conecté el proyecto con mi repositorio en GitHub y subí el código:

git remote add origin https://github.com/SxmsDev/pokedex.git
git branch -M main
git push -u origin main
Creación de cuenta en Azure for Students

Para poder desplegar la aplicación en la nube, creé una cuenta en Azure utilizando el programa de estudiantes.

Primero ingresé al sitio oficial de Microsoft Azure y accedí a la sección "Free for Students". Luego inicié el registro con mi correo institucional.

Posteriormente, completé un formulario donde se solicitaba información personal como dirección, número de teléfono y el nombre de la institución educativa.

Como parte del proceso de seguridad, Microsoft solicitó una verificación adicional mediante la aplicación Microsoft Authenticator. Desde mi dispositivo móvil, aprobé la solicitud de inicio de sesión, lo que permitió completar la validación de identidad.

Una vez finalizado el proceso, obtuve acceso al portal de Azure, lo que me permitió continuar con el despliegue de la aplicación.

Dificultades encontradas

Durante el desarrollo de esta fase, se presentaron algunos inconvenientes:

Al intentar subir el código al repositorio, se generó un error de permisos (error 403), debido a que inicialmente se estaba utilizando una cuenta de GitHub diferente a la del repositorio creado.
Se presentó dificultad al no recordar la contraseña de una cuenta anterior, lo que obligó a trabajar con una nueva cuenta y repositorio.
Git mantenía credenciales almacenadas de la cuenta anterior, lo que generaba conflictos al realizar el comando git push. Este problema se solucionó eliminando las credenciales guardadas en el sistema.

Estos inconvenientes fueron resueltos mediante la correcta configuración del repositorio remoto y la autenticación adecuada utilizando un token de acceso personal.
