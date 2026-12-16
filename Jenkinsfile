pipeline{
    agent any
    environment{
        PATH = "/opt/maven/bin:$PATH"
    }
    stages{
        stage("Build"){
            steps{
                sh 'mvn clean package'
            }
        }
        stage("sonarqube scanner"){
            environment{
                scannerHome = tool 'sonarqube scanner install'
            }
            steps{
                withsSonarQubeEnv('dinu'){
                    sh "${scannerHome}/bin/sonar-scanner"
                }
            }
        }
    }
}
