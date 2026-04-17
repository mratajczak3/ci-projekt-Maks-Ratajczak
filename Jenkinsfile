pipeline {
	agent any
	
	stages {
		stage('Info') {
			steps {
                // Numer buildu + gałąź
				echo 'Numer build-u to: ' + env.BUILD_NUMBER
                echo 'Nazwa gałęzi to: ' + env.BRANCH_NAME
				sh 'python3 --version'
			}
		}
		stage('Testy') {
			steps {
                // Testy
				sh 'python3 test_app.py'
			}
		}
		stage('Build') {
			steps {
                // Budowanie obrazu Dockera
                docker.build('my-python-app:latest', '.')
			}
		}
        stage('Deploy') {
            steps {
                docker.build
                // Uruchomienie kontenera Dockera
                sh 'docker run -d -p 5000:5000 my-python-app:latest'
	}
	post {
		success {
			echo 'Pipeline OK'
		}
		failure {
			echo 'Pipeline NIEUDANY'
		}
	}
}