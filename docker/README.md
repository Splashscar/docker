---------REPORTE SOBRE APENDRIZAJE DE DOCKER---------

Conceptos apendidos en los videos:
    1. Hay muchos comandos en docker, algunos muy especificos para crear cosas, como para crear contenedores, imagenes, redes y demas cosas, voy a poner los comandos mas usados para hacer esto.

        - El comando para instalar una imagen lista para trabajar es "docker pull" despues del pull va el nombre de la imagen que queremos instalar, puede ser node, mongo, python y otras muchas mas. Tambien si queremos instalar una version de la imagen especifica solo agregamos despues del nombre de la imagen ":" y el numero de la version que queramos instalar.
        
        - El comando para revisar que ya esta la imagen instalada es "docker images", con esto verificaremos que se instalo correctamente.

        - El comando para borrar o desinstalar una de estas imagenes es "docker image rm" y el nombre de la imagen y la version si es necesario.

        - El comando para crear un contenedor es "docker create" y el nombre de la imagen que estamos ultilizando. Para iniciar este contenedor usamos "docker start" y el id del contenedor.

        - El comando para ver los contenedores que esten activos en ese momento es "docker ps" y si queremos ver todos los contenedores asi esten desactivados o no, es "docker ps -a" con esto podremos ver todos los contenedores que esten creados. Igual si queremos borrar un contenedor usamos "docker rm" y el nombre o id del contenedor.

        - Los contenedores pueden tener un nombre para poder identificarlos mejor en vez que hacerlo con el ID, y podremos hacer esto con "docker create --name" y el nombre del contenedor despues del nombre pondremos el nombre de la imagen.

        - Tambien podemos agregarle un puerto a este contenedor manualmente, y esto lo podemos hacer con "docker create -p 27017:27017 --name felipe mongo", puse un nombre de ejemplo. Ha esto se le llama mapear el puerto, y es que le decimos manualmente a que puerto debe conectarse el contenedor.

        - Hay un comando que nos permite ver todo lo que esta haciendo internamente este contenedor, y lo podremos ver con "docker logs" y el nombre que le pusimos al contenedor.

        - Hay un comando que integra todos estos pasos para poder hacer un contenedor personalisado con solo una linea de codigo, y es "docker run  --name felipe -p 27017:27017 -d mongo", con esto podremos crear un contenedor personalizado rapido y sencillo. La palabra "run" es clave para que esto pase.

        - Si queremos parar un contenedor usaremos el comando "docker stop" y el nombre del contenedor.

        - Siqueremos crear una red para nuestros contenedores, es muy facil, usaremos "docker network create" y el nombre que le quieras poner a la red.


    2. También aprendí que podemos crear nuestras propias imágenes personalizadas usando un archivo llamado "Dockerfile". 
       En este archivo escribimos las instrucciones que Docker seguirá para construir nuestra imagen, por ejemplo:
       
            from node:25
            run mkdir -p /home/app
            copy . /home/app
            expose 3000
            cmd ["node", "/home/app/index.js"]
       
       Con esto, Docker sabe qué imagen base usar (en este caso Node.js), qué archivos copiar, qué dependencias instalar y qué comando ejecutar al final.
       Para construir la imagen usamos el comando:
            docker build -t nombre_imagen .
       El punto (.) significa que el Dockerfile está en la carpeta actual.

       Después de construir la imagen, podemos ejecutarla con:
            docker run -p 3000:3000 nombre_imagen
       Esto levanta un contenedor a partir de nuestra imagen personalizada.

    3. También entendí cómo se pueden conectar varios contenedores entre sí usando redes.
       Por ejemplo, si tengo una base de datos MongoDB y una aplicación Node.js, puedo crear una red con:
            docker network create mi_red
       Luego ejecuto ambos contenedores dentro de esa red:
            docker run -d --name mongo --network mi_red mongo
            docker run -d --name app --network mi_red node
       Así, ambos pueden comunicarse entre sí sin problema.

    4. También se usó una herramienta llamada "Docker Compose".
       Esta herramienta nos permite levantar varios contenedores al mismo tiempo usando un archivo llamado "docker-compose.yml".
       En ese archivo se define cada servicio, sus puertos, dependencias y redes.
       Por ejemplo:

            version: "3.9"
            services:
            chanchito:
                build: .
                ports:
                - "3000:3000"
                links:
                - monguito
            monguito:
                image: mongo
                ports:
                - "27017:27017"
                environment:
                - MONGO_INITDB_ROOT_USERNAME: felipe
                - MONGO_INITDB_ROOT_PASSWORD: 1234
                volumes:
                - mongo-data:/data/db

            volumes:
            mongo-data:

       Luego solo usamos el comando:
            docker-compose up -d
       Y automáticamente se crean los contenedores, las redes y todo el entorno.
       Para detenerlos, simplemente usamos:
            docker-compose down

    5. Finalmente, comprendí que Docker es una herramienta muy poderosa para desarrolladores.
       Nos permite tener nuestros entornos limpios, sin errores de compatibilidad, y facilita muchísimo el trabajo en equipo.
       Aunque tuve algunos errores al correr la aplicación del video, el proceso me ayudó a entender la lógica detrás de Docker y cómo todo encaja perfectamente.

reflexiones propias:
    - Docker es una forma de trabajo en equipo muy avanzada, que nos permite que varias personas esten trabajando al mismo tiempo, ademas de que en caso de que llegue un nuevo desarrollador al trabajo, solo tiene que ejecurtar un comando y ya se le descarga todo lo necesario para seguir con el trabajo. Eso me parece espectacular.

    - La forma en la que se usa es bastante clara, sus comando no son tan complicados y no son dificiles de entender, practicando unos pocos dias ya podrias aprendertelos de memoria.

    - Los videos son muy claros, explican muy bien todo y de manera clara.
    
    - Podria tener algunos desafios como que para nosotros que aun no sabemos crear aplicaciones se nos dificulte un poco mas el tema de conectarla con docker, pero todo se aprende, tambien que tiene muchos comandos y podria ser un poco tedioso acordarse de todos y sus funciones.

    - Tiene muchas ventajas a comparacion de otras formas desarrollar aplicaciones, con docker usamos contenedores que son como conjuntos dentro de la app que es lo que la hace funcionar. Ademas que ocupa mucho menos espacio a la hora de descargar imagenes.


Busquedas adicionales:
Ademas de los videos que el profesor nos encomendo vi unos pocos msa cortos para terminar de conceptualizar todo
    -https://youtu.be/9eTVZwMZJsA?si=nEc9OONE84fWGMCz
    -https://youtu.be/gjRoNFopFig?si=8eBurqBoUhGUlGyc
    -https://youtu.be/OEvHEeDpg_o?si=eg7GMbie5D_8yBQj



