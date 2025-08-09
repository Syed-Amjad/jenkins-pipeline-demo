@Library('myLib') _
import org.example.Utils

pipeline {
    agent any

    stages {
        stage('Greeting') {
            steps {
                script {
                    greet('Syed') // Calls the shared library function
                }
            }
        }

        stage('Parallel Tasks') {
            parallel {
                stage('Task A') {
                    steps {
                        script {
                            echo Utils.shout("running task A")
                        }
                    }
                }
                stage('Task B') {
                    steps {
                        script {
                            echo Utils.shout("running task B")
                        }
                    }
                }
            }
        }
    }
}
