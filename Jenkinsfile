pipeline {
    agent any

    parameters {
        string(
            name: 'USERNAME',
            defaultValue: 'Ramachandra',
            description: 'Enter your name'
        )

        choice(
            name: 'BRANCH',
            choices: ['main', 'test', 'dev'],
            description: 'Choose your branch name'
        )
    }

    stages {
        stage('Print Username and Branch name') {
            steps {
                echo "Username:- ${params.USERNAME}"
                echo "Branch:- ${params.BRANCH}"
            }
        }
    }
}
