@Library('my-shared-lib') _

pipeline {
    agent any

    stages {
        stage('Hello') {
            steps {
                sayHello('Adeel')
            }
        }

        stage('Build') {
            steps {
                script {
                    def utils = new org.example.Utilities(this)
                    utils.buildApp()
                }
            }
        }

        stage('Deploy') {
            steps {
                script {
                    def utils = new org.example.Utilities(this)
                    utils.deployApp()
                }
            }
        }
    }
}
