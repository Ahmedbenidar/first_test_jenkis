pipeline {
    agent any

    stages {
        stage('Tool Install') {
            steps {
                bat 'mvn -v'
            }
        }

        stage('Git Clone') {
            steps {
                echo 'Repository already checked out by Jenkins'
            }
        }

        stage('Build') {
            steps {
                dir('POV-JAVA') {
                    bat 'mvn clean install'
                }
            }
        }

        stage('Create Docker Image') {
            steps {
                bat 'docker build -t point-of-sale .'
            }
        }

        stage('Run') {
            steps {
                bat 'docker rm -f point-of-sale || exit 0'
                bat 'docker run -d --name point-of-sale -p 8282:8282 point-of-sale'
            }
        }
    }
}
