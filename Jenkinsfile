pipeline {
    agent any
    stages {
        stage('Validar Evidencias') {
            steps {
                bat 'dir evidencia_interfaces.json README.md'
            }
        }
    }
}
