# Festival DevOps Music Fest 2026

## Descripción

Proyecto académico desarrollado para la evidencia de aprendizaje de Git y GitHub del programa DevOps y Contenedores (Docker).

## Tecnologías utilizadas

* HTML5
* CSS3
* Python
* Flask
* Docker
* Docker Compose
* Git
* GitHub

## Estructura del proyecto

festival-devops/

├── frontend/

│ ├── index.html

│ └── style.css

├── backend/

│ ├── app.py

│ ├── requirements.txt

│ └── Dockerfile

├── docker-compose.yml

└── README.md

## Control de versiones

Se implementó Git Flow básico mediante las siguientes ramas:

* main
* feature-landing
* feature-backend
* feature-artistas
* feature-tickets
* feature-contacto

## Ejecución con Docker

```bash
docker-compose up --build
```

La aplicación Flask estará disponible en:

```text
http://localhost:5000
```

## Autor

Maria Salome Garcia Calle Aprendiz Sena ficha 3223877
