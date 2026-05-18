### Archivos que Automatizan los retos de sql Injection  ### 
Script en python el cual tiene como objetivo profundizar en el hacking etico explorando la pagina
picoctf.org desarrollando distintos retosd de esta indole, centradoce en SQL INJECTION para esto se trabaja 
sobre los ejercicios : 
Irish-Name-Repo 1
Irish-Name-Repo 2
Irish-Name-Repo 3

Donde automatizamos el envio del los payload adecuados para acceder al sistema mediante sintaxis SQL vulnerando los distintos formularios propuestos por la pagina donde podemos inyectar sintaxis SQL cumpliendo el objetivo el cual es traer  la bandera para pasar el ejercicio correctamente, envio solicitud Post al enpoin que exhibe la pagina trayendo la respuesta html de la pagina para capturar la flag, condenzando conocimeinto de hacking y solicitudes http.  

Donde generamos un pequeño inofrme en formato txt de esta ejecucion.



## Plataforma 
PicoCTF es una plataforma de competencia Capture The Flag desarrollada por Carnegie
Mellon University, diseñada específicamente para estudiantes de pregrado. Sus retos de Web
Exploitation incluyen SQL Injection entre otras vulnerabilidades. El formato CTF agrega un
componente adicional de análisis y pensamiento crítico, ya que los retos no indican
directamente qué vulnerabilidad explotar.

### Preliminares
Pasos 
1 Ir a: picoctf.org 
Acceder a la plataforma
2 Crear cuenta gratuita con correo
electrónico
El registro es inmediato y gratuito
3 Ir a 'Practice' → 'Web Exploitation' Filtrar los retos de explotación web
4 Buscar retos : 
Irish-Name-Repo 1
Irish-Name-Repo 2
Irish-Name-Repo 3
5 Lanzar la instancia para acceder a la pagina dde pruebas 
6 ir a la url resultante : ejemplo // http://fickle-tempest.picoctf.net:64977


## Dependencias 
- python  3.14.3

- Crear entorno virtual para la ejecuion de este 

- python -m venv venv

- Activar entorno 

- .\venv\Scripts\Activate.ps1  

- Installar dependencias 

- pip install -r requirements.txt 

-  pip install requests  // Libreria utilizada 


## Ejecucion

- Cambiar la URL de las distintas intancias generadas en la variable BASE_URL

- Ejecutar en powershell el script del ejercicio deseado (repo1,repo2,repo3)

- python repo1.py

- python repo2.py

- python repo3.py








