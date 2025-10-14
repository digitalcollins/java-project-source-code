pipeline{
    agent any
    tools{
        maven 'maven-3.8'
    }
    stages{

        // stage('Prepare Workspace') {
        //     steps {
        //         cleanWs()
        //         checkout scm
        //     }
        // }
        // sonar cloud analysis
        stage('Compile and Run Sonar Analysis'){
            steps{
                script {
                    withCredentials([string(credentialsId: 'digitalcollinstoken', variable: 'digitalcollinstoken')]) {
                        sh 'mvn clean verify sonar:sonar -Dsonar.token=$digitalcollinstoken -Dsonar.organization=digitalcollins1 -Dsonar.projectKey=digitalcollins1 -Dsonar.host.url=https://sonarcloud.io'
                    }
                }
            }
        }

        stage('Run scan analysis with Snyk '){
            steps{
                script {
                    withCredentials([string(credentialsId: 'SNYK_TOKEN', variable: 'SNYK_TOKEN')]) {
                        sh "mvn snyk:test -fn"
                    }
                }
            }
        }

        stage('Build docker image'){
            steps{
                withDockerRegistry([credentialsId:'dockerhubcred', url: '']) {
                    script{
                        app = docker.build("myapp")
                    }
                }
            }
        }

        stage('Push Docker Image to ECR'){
            steps{
                script{
                    docker.withRegistry('https://644126080585.dkr.ecr.us-east-1.amazonaws.com/myapp','ecr:us-east-1:aws-credentials') {
                    app.push("latest")
                }
                }
            }
        }

        stage('Deploy to kubernetes'){
            steps{
                script{
                   withKubeConfig([credentialsId: 'kubelogin']) {
                    sh 'kubectl delete all --all -n devsecops'
                    sh 'kubectl apply -f deployment.yaml -n devsecops'
                   }
                    
                }
            }
        }

        // post stage to clean
        stage('Clean up workspace'){
            steps{
                cleanWs()
            }
        }

    }


}
