pipeline {
    agent any

    options {
        disableConcurrentBuilds()
        skipDefaultCheckout()
        timeout(time: 25, unit: 'MINUTES')
    }

    environment {
        CI = 'true'
        HUSKY = '0'
    }

    stages {
        stage('Checkout from GitHub') {
            steps {
                checkout scm
            }
        }
        stage('Toolchain') {
            steps {
                script {
                    if (isUnix()) { sh 'node --version && npm --version' }
                    else { bat 'node --version && call npm --version' }
                }
            }
        }
        stage('Backend: build and unit tests') {
            steps {
                dir('applications/dme_backend-main') {
                    // Prisma requires a URL during client generation. This step never connects to it.
                    withEnv(['DATABASE_URL=postgresql://ci:ci@127.0.0.1:5432/b2b_ci']) {
                        script {
                            if (isUnix()) {
                                sh '''
                                    npm ci
                                    npm run prisma:generate
                                    npm run build
                                    npm test -- --runInBand
                                '''
                            } else {
                                bat '''
                                    call npm ci || exit /b 1
                                    call npm run prisma:generate || exit /b 1
                                    call npm run build || exit /b 1
                                    call npm test -- --runInBand || exit /b 1
                                '''
                            }
                        }
                    }
                }
            }
        }
        stage('Frontend: unit tests and build') {
            steps {
                dir('applications/dme_frontend-main') {
                    script {
                        if (isUnix()) {
                            sh '''
                                npm ci
                                npm test
                                npm run build
                            '''
                        } else {
                            bat '''
                                call npm ci || exit /b 1
                                call npm test || exit /b 1
                                call npm run build || exit /b 1
                            '''
                        }
                    }
                }
            }
        }
    }
}
