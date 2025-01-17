pipeline {
    agent any

    stages {
        stage('Read YAML') {
            steps {
                script {
                    def pipelineConfig = readYaml file: 'pipeline.yml'

                    pipelineConfig.stages.each { stageData ->
                        stage(stageData.name) {
                            steps {
                                sh stageData.command
                            }
                        }
                    }
                }
            }
        }
    }
}
