pipeline {
    agent any

    tools {
        jdk 'JDK8'
    }

    environment {
        DEVELOPER = 'Rahul'
        COFFEE = 'LOW'
        BUGS = 'UNKNOWN'
        COMPANY = 'Dream Company'
    }

    options {
        timestamps()
        timeout(time: 15, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    stages {

        stage('Welcome to Developer Hell 😈') {
            steps {
                echo """
                =====================================
                  WELCOME TO ${COMPANY}
                  Developer: ${DEVELOPER}
                  Coffee Level: ${COFFEE}
                  Bug Status: ${BUGS}
                =====================================
                """
            }
        }

        stage('Parallel Investigation 🔍') {
            parallel {

                stage('Java Police ☕') {
                    steps {
                        sh '''
                            echo "Java is under investigation..."
                            java -version
                            echo "Java is innocent... for now."
                        '''
                    }
                }

                stage('Maven Shopping 🛒') {
                    steps {
                        sh '''
                            echo "Maven is buying dependencies..."
                            mvn -version
                            echo "Your disk space has filed a complaint."
                        '''
                    }
                }

                stage('Java Examination 🎓') {
                    steps {
                        dir('java-project') {
                            echo 'Starting Java examination...'
                            
                            sh '''
                                echo "Checking Maven..."
                                mvn -version

                                echo "Compiling Java code..."
                                mvn clean compile

                                echo "Running JUnit tests..."
                                mvn test

                                echo "Congratulations! You passed!"
                            '''
                        }
                    }
                }

                stage('Python Interrogation 🐍') {
                    steps {
                        sh '''
                            echo "Python is questioning Java..."
                            python3 --version
                            echo "Python: Why do you need so many classes?"
                        '''
                    }
                }

                stage('Linux Detective 🕵️') {
                    steps {
                        sh '''
                            echo "Investigating developer environment..."
                            whoami
                            pwd
                            df -h
                            free -h
                            echo "Linux knows all your secrets."
                        '''
                    }
                }
            }
        }

        stage('Developer Performance Review 📊') {
            steps {
                script {
                    echo "Developer: ${DEVELOPER}"
                    echo "Productivity: 99%"
                    echo "Actual work: 1%"
                    echo "Stack Overflow tabs: 47"
                    echo "Coffee dependency: CRITICAL"
                }
            }
        }

        stage('Bug Hunting 🐛') {
            steps {
                script {
                    catchError(buildResult: 'SUCCESS', stageResult: 'UNSTABLE') {
                        echo "Searching for bugs..."
                        echo "Bug found!"
                        echo "Bug says: I live here now."
                        sh 'exit 1'
                    }

                    echo "Bug hunting finished!"
                    echo "Developer has decided to call it a feature."
                }
            }
        }

        stage('Python Execution 🐍') {
            steps {
                timeout(time: 1, unit: 'MINUTES') {
                    retry(2) {
                        sh '''
                            echo "Running Python..."
                            python3 test.py
                            echo "Python execution completed!"
                        '''
                    }
                }
            }
        }

        stage('Manager Approval 👨‍💼') {
            steps {
                echo "Manager: Is the project finished?"
                echo "Developer: Yes!"
                echo "Manager: Can you change the entire architecture?"
                echo "Developer: Initiating internal shutdown..."
            }
        }

        stage('Final Boss 👹') {
            steps {
                echo "Compiling developer confidence..."
                echo "Checking production readiness..."
                echo "Checking whether developer is still awake..."
                sleep 3
                echo "Developer is alive!"
            }
        }

        stage('Mission Accomplished 🚀') {
            steps {
                echo "BUILD SUCCESSFUL!"
                echo "Your bugs have been promoted to production."
                echo "Congratulations, Developer!"
            }
        }
        stage('Developer Roast 🔥') {
            steps {
                script {
                    def jokes = [
                        "Your code works? Even miracles happen!",
                        "Stack Overflow is your real senior developer.",
                        "Your bugs have better job security than you.",
                        "Code quality: Manager says excellent, compiler says NO!",
                        "You fixed one bug and created three new features."
                    ]

                    def randomJoke = jokes[new Random().nextInt(jokes.size())]

                    echo "🔥 DEVELOPER ROAST: ${randomJoke}"
                }
            }
        }
        stage('Java Build - Developer Under Pressure 💀') {
            steps {
                sh '''
                    echo "Developer is praying..."
                    echo "Maven is checking your code quality..."
                    mvn clean package
                    echo "BUILD COMPLETED! You are not fired today."
                '''
            }
        }
    }
    post {
        success {
            script {
                def jokes = [
                    "🔥 You are a genius today!",
                    "🚀 Your code works. NASA is calling!",
                    "😂 Even your bugs are taking a holiday!",
                    "☕ Build successful. Time for coffee!",
                    "👑 Developer of the year!"
                ]

                echo jokes[new Random().nextInt(jokes.size())]
            }
        }

        failure {
            script {
                def jokes = [
                    "💀 Your code failed. Update your resume!",
                    "😂 The compiler is smarter than you!",
                    "🐛 Your bugs have defeated Jenkins!",
                    "😭 Manager: Why is the build red?",
                    "🔥 Production is safe. Your build never reached it!"
                ]

                echo jokes[new Random().nextInt(jokes.size())]
            }
        }

        always {
            echo "Build Number: ${BUILD_NUMBER}"
            echo "Final Status: ${currentBuild.currentResult}"
            echo "Thanks for wasting CPU cycles with Jenkins!"
        }
    }
}