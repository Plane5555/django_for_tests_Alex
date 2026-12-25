
pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        PYTHONUNBUFFERED = '1'
        PIP_DISABLE_PIP_VERSION_CHECK = '1'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Python environment') {
            steps {
                sh '''
                    python3 --version
                    python3 -m venv .venv
                    . .venv/bin/activate
                    python -m pip install --upgrade pip
                    pip install -r requirements.txt
                '''
            }
        }

        stage('Django checks') {
            steps {
                sh '''
                    . .venv/bin/activate
                    python manage.py check
                '''
            }
        }

        stage('Database migrations') {
            steps {
                sh '''
                    . .venv/bin/activate
                    python manage.py migrate --noinput
                '''
            }
        }

        stage('Run tests') {
            steps {
                sh '''
                    . .venv/bin/activate
                    python manage.py test --verbosity=2
                '''
            }
        }

        stage('Docs') {
            steps {
                sh '''
                    . .venv/bin/activate
                    mkdocs build
                    python -c "import shutil; shutil.make_archive('docs-site', 'zip', 'site')"
                '''
            }
            post {
                success {
                    archiveArtifacts artifacts: 'docs-site.zip'
                }
            }
        }
    }
}
