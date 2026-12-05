// Pipeline de la Entrega 2.
// Prueba el código, construye los dos contenedores de la Entrega 1
// (calculadora y bitácora) y comprueba la ida y vuelta por el nombre del servicio.
pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timeout(time: 20, unit: 'MINUTES')
    }

    stages {
        stage('Pruebas unitarias') {
            agent {
                docker {
                    image 'python:3.13.18-slim-bookworm'
                }
            }
            steps {
                sh '''
                    mkdir -p reportes
                    python -m venv .venv
                    . .venv/bin/activate
                    pip install --quiet pytest
                    pytest --junitxml=reportes/pruebas.xml
                '''
            }
            post {
                always {
                    junit allowEmptyResults: true, testResults: 'reportes/pruebas.xml'
                }
            }
        }

        stage('Preparar entorno') {
            steps {
                withCredentials([string(credentialsId: 'bitacora-token', variable: 'BITACORA_TOKEN')]) {
                    sh '''
                        printf "BITACORA_TOKEN=%s\\nAPP_ENV=pruebas\\n" "$BITACORA_TOKEN" > .env
                    '''
                }
            }
        }

        stage('Construir contenedores') {
            steps {
                sh '''
                    docker compose build
                    echo "=== Imagenes de la Entrega 1 ==="
                    docker images --format "{{.Repository}}:{{.Tag}} {{.ID}} {{.Size}}" | grep -E "^(calculadora|bitacora):"
                '''
            }
        }

        stage('Probar comunicacion') {
            steps {
                sh '''
                    docker compose up -d --wait
                    CALCULADORA_URL=http://host.docker.internal:5000/operar python3 jenkins/probar_comunicacion.py
                '''
            }
        }
    }

    post {
        always {
            sh 'docker compose down -v || true'
        }
        success {
            echo "Build ${env.BUILD_NUMBER} OK: calculadora y bitacora construidas y comunicadas"
        }
        failure {
            echo "El pipeline detuvo la entrega. Revisa la etapa en rojo."
        }
    }
}
