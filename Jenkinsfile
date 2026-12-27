pipeline {
    agent any

    tools {
        jdk 'JDK8'
    }

    options {
        timeout(time: 10, unit: 'MINUTES')
        timestamps()
    }

    stages {

        stage('Welcome to Hell 😈') {
            steps {
                echo '======================================'
                echo ' Welcome Developer!'
                echo ' Your code is innocent until it fails.'
                echo '======================================'
                sleep 2
            }
        }

        stage('Checking Java ☕') {
            steps {
                sh '''
                    echo "Checking whether Java is alive..."
                    java -version
                    echo "Java is alive! Developer is still suspicious."
                '''
            }
        }

        stage('Maven Shopping 🛒') {
            steps {
                sh '''
                    echo "Maven is shopping for dependencies..."
                    echo "Downloading things you did not know existed..."
                    mvn -version
                    echo "Shopping completed! Your disk space is crying."
                '''
            }
        }

        stage('Python Police 🐍') {
            steps {
                sh '''
                    echo "Python is reviewing Java code..."
                    echo "Python: Why are you making everything complicated?"
                    python3 test.py
                    echo "Python approved! Java is still under investigation."
                '''
            }
        }

        stage('Code Review by ChatGPT 🤖') {
            steps {
                echo 'Reviewing your code...'
                echo 'AI says: Looks good!'
                echo 'AI says: Actually, there are 47 bugs.'
                echo 'AI says: Never mind, let us blame the requirements.'
                sleep 2
            }
        }

        stage('Developer Mental Health Check 🧠') {
            steps {
                echo 'Checking developer mental health...'
                echo 'Error count: Unknown'
                echo 'Coffee level: Critical'
                echo 'Salary status: Still processing...'
                sleep 2
            }
        }

        stage('Production Deployment 🚀') {
            steps {
                echo 'Deploying to production...'
                echo 'Please do not touch anything!'
                echo 'Developer has entered panic mode.'
                sleep 2
            }
        }

        stage('Final Boss: Manager Approval 👨‍💼') {
            steps {
                echo 'Manager: Is it completed?'
                echo 'Developer: Yes!'
                echo 'Manager: Can you add one small feature?'
                echo 'Developer: Build failed internally.'
                sleep 2
            }
        }

        stage('The End 🎬') {
            steps {
                echo '======================================'
                echo ' BUILD SUCCESSFUL!'
                echo ' Bugs have successfully changed location.'
                echo ' Developer needs a vacation.'
                echo '======================================'
            }
        }
    }

    post {
        success {
            echo '🎉 SUCCESS: You are a genius!'
            echo 'But please do not push directly to main.'
        }

        failure {
            echo '💀 FAILURE: It is not a bug, it is a feature!'
            echo 'Developer is now updating their resume.'
        }

        always {
            echo '======================================'
            echo ' Jenkins pipeline finished.'
            echo ' Thank you for wasting your CPU with us.'
            echo '======================================'
        }
    }
}