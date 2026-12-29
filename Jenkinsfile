pipeline {

    agent {
        label 'Agent1'
    }
    stages {

        stage('Checkout from GitSCM') {
            steps {
                git(
                    url: 'https://github.com/hemanthg1903/SampleWebApplication.git',
                    branch: 'main',
                    credentialsId: 'Git_Hub_Token'
                )
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean install'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Deploy to JFrog') {
            steps {
                configFileProvider([
                    configFile(
                        fileId: '5681f81c-8617-4470-a44d-e5b939f951ac',
                        variable: 'MAVEN_SETTINGS'
                    )
                ]) {
                    sh '''
                        mvn deploy -s "$MAVEN_SETTINGS"
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Build, Test and JFrog deployment successful!'
        }

        failure {
            echo 'Pipeline failed. Please check the console output.'
        }

        always {
            echo 'Pipeline execution completed !!.'
        }
    }
}
