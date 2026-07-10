pipeline {

    agent any


    stages {


        stage('Checkout') {

            steps {

                echo 'Getting source code'

            }

        }


        stage('Build') {

            steps {

                echo 'Building project'

            }

        }


        stage('Test') {

            steps {

                echo 'Running tests'

            }

        }


    }


    post {


        success {

            echo 'Pipeline SUCCESS'

        }


        failure {

            echo 'Pipeline FAILED'

        }


    }

}
