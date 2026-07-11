pipeline {
    agent any

    options {
        timestamps()
    }

    stages {
        stage('1. Checkout desde Git') {
            steps {
                echo 'Descargando el proyecto desde GitHub...'
                checkout scm
            }
        }

        stage('2. Verificar Docker') {
            steps {
                echo 'Verificando Docker y Docker Compose...'
                sh '''
                    docker --version
                    docker compose version
                '''
            }
        }

        stage('3. Docker Compose Down') {
            steps {
                echo 'Deteniendo el despliegue anterior...'
                sh 'docker compose down --remove-orphans || true'
            }
        }

        stage('4. Docker Compose Pull') {
            steps {
                echo 'Descargando las imágenes actualizadas...'
                sh 'docker compose pull'
            }
        }

        stage('5. Docker Compose Up') {
            steps {
                echo 'Levantando WordPress y MySQL...'
                sh 'docker compose up -d'
            }
        }

        stage('6. Validar contenedores') {
            steps {
                echo 'Verificando los contenedores activos...'
                sh 'docker compose ps'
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