pipeline {
    agent any
    
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'http://192.168.100.103:3000/Hospital/hms-doctor-service.git'
            }
        }
        
        stage('Read YAML') {
            steps {
                script {
                    def yamlFile = readYaml file: 'config.yaml'
                    echo "YAML Content: ${yamlFile}"
                }
            }
        }
        
        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }
    }
}