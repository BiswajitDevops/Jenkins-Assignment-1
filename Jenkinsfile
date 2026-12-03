
pipeline {
    agent any

    triggers {
        pollSCM('H/1 * * * *')
    }

    environment {
        TARGET_DIR = 'C:\\Jenkins-Assignment\\GitContent'
    }

    stages {

        stage('Checkout Git Repository') {
            steps {
                echo 'Pulling latest code from develop branch'

                checkout scm
            }
        }

        stage('Create Destination Folder') {
            steps {
                bat '''
                    if not exist "%TARGET_DIR%" (
                        mkdir "%TARGET_DIR%"
                    )
                '''
            }
        }

        stage('Copy Git Content') {
            steps {
                bat '''
                    robocopy "%WORKSPACE%" "%TARGET_DIR%" /E /XD .git
                    if %ERRORLEVEL% LEQ 7 exit /b 0
                    exit /b %ERRORLEVEL%
                '''
            }
        }

        stage('Verify Files') {
            steps {
                bat 'dir "%TARGET_DIR%"'
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Git content copied to destination folder!'
        }

        failure {
            echo 'ERROR: Jenkins pipeline failed!'
        }
    }



pipeline {
    agent any

    triggers {
        pollSCM('H/1 * * * *')
    }

    stages {
        stage('Git Checkout') {
            steps {
                git branch: 'develop',
                    url: 'https://github.com/BiswajitDevops/https://github.com/BiswajitDevops/Jenkins-Assignment-1.git'
            }
        }

        stage('Verify Files') {
            steps {
                bat 'dir'
            }
        }
    }
}
}


