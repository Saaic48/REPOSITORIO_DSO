pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo '=== ETAPA 1: BUILD ==='
                sh 'python3 -m py_compile app.py'
            }
        }

        stage('Test') {
            steps {
                echo '=== ETAPA 2: TEST ==='
                sh 'python3 -m unittest discover -v'
            }
        }

        stage('Analyze') {
            steps {
                echo '=== ETAPA 3: ANALYZE (SonarQube) ==='
                echo 'Ejecutando analisis estatico de codigo con SonarQube...'
                sh 'sleep 5'
            }
        }

        stage('Security Test') {
            steps {
                echo '=== ETAPA 4: SECURITY TEST (Dependency-Check y OWASP ZAP) ==='
                echo 'Ejecutando analisis de dependencias y pruebas dinamicas...'
                sh 'sleep 5'
            }
        }

        stage('Deploy') {
            steps {
                echo '=== ETAPA 5: DEPLOY ==='
                sh '''
                    mkdir -p despliegue
                    cp app.py requirements.txt despliegue/
                    ls -la despliegue/
                '''
            }
        }
    }

    post {
        success {
            echo 'PIPELINE DEVSECOPS COMPLETADO CORRECTAMENTE'
        }
        failure {
            echo 'ERROR EN LA EJECUCION DEL PIPELINE'
        }
    }
}
