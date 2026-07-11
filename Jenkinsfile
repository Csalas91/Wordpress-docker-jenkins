pipeline {
    agent any

    stages {

        stage('1. Checkout desde Git') {
            steps {
                echo 'Descargando el proyecto desde GitHub...'
                checkout scm
            }
        }

        stage('2. Docker Compose Down') {
            steps {
                echo 'Deteniendo el despliegue anterior...'
                bat 'docker compose down --remove-orphans'
            }
        }

        stage('3. Docker Compose Pull') {
            steps {
                echo 'Descargando las imágenes actualizadas...'
                bat 'docker compose pull'
            }
        }

        stage('4. Docker Compose Up') {
            steps {
                echo 'Levantando WordPress y MySQL...'
                bat 'docker compose up -d'
            }
        }

        stage('5. Validar contenedores') {
            steps {
                echo 'Verificando los contenedores activos...'
                bat 'docker ps'
            }
        }
    }

    post {
        success {
            echo 'Despliegue completado correctamente.'
        }

        failure {
            echo 'El despliegue presentó errores.'
        }
    }
}