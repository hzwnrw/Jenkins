pipeline {
    agent any

    stages {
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