pipeline {
    agent any

    stages {
        stage('Cloning') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/username/repo.git'
            }
        }

        stage('Deploy') {
            steps {
                sh 'sudo cp index.html /var/www/html/'
            }
        }

        stage('Restart') {
            steps {
                sh 'sudo systemctl restart apache2'
            }
        }
    }
}
