pipeline {
    // Define el pipeline principal de Jenkins.
    agent any

    tools {
        // Indica que se usará Node.js para ejecutar los comandos del pipeline.
        // Set the configuration to be used
        nodejs 'node24-lts' //Nombre configurado en Jenkins //Name of the configuration previously set in jenkins
    }

    stages {
        // Descarga el código del repositorio antes de ejecutar cualquier tarea.
        // Donwload code from github repo before running any taks
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Check node version'){
            steps{
                sh 'node -v'
                sh 'npm -v'
                //sh 'cat package-lock.json | grep -A2 "@emnapi/core"'
            }
        }
        // Instala las dependencias del proyecto y los componentes necesarios de Playwright.
        stage('Install Dependencies') {
            steps {
                sh 'npm ci'
                sh 'npx playwright install --with-deps'
            }
        }
        

        // Ejecuta las pruebas automatizadas de Playwright.
        stage('Run Playwright Tests') {
            steps {
                sh 'npx playwright test'
            }
        }
    }

    post {
        // Se ejecuta siempre, aunque las pruebas pasen o fallen.
        always {
            publishHTML(target: [
                allowMissing: false,
                alwaysLinkToLastBuild: true,
                keepAll: true,
                reportDir: 'playwright-report',
                reportFiles: 'index.html',
                reportName: 'Playwright HTML Report'
            ])
        }

        // Muestra un mensaje si alguna prueba falla.
        failure {
            echo 'Las pruebas de Playwright han fallado.'
        }
    }
}