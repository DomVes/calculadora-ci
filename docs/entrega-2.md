# Entrega 2. Jenkins como gestor de operaciones

El documento que se sube en la plataforma es [Entrega2_Jenkins_caracteristicas.pdf](Entrega2_Jenkins_caracteristicas.pdf). Describe las características para implementar Jenkins sobre los dos contenedores de la entrega 1 y sigue la guía institucional APA 7.

Jenkins se levanta con `docker compose -f docker-compose.jenkins.yml up -d --build`. El pipeline está en el `Jenkinsfile` de la raíz. El disparo es automático por Poll SCM sobre https://github.com/DomVes/calculadora-ci.
