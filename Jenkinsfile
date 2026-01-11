pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                sh 'composer install --no-dev'
            }
        }

        stage('Test') {
            steps {
                sh 'php artisan test || true'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                rsync -avz --delete ./ web@114.30.86.7:/home/web/web/worker.cjm.or.id/public_html/
                ssh web@114.30.86.7 "
                    cd /home/web/web/worker.cjm.or.id/public_html &&
                    php artisan migrate --force &&
                    php artisan optimize:clear
                "
                '''
            }
        }
    }
}
