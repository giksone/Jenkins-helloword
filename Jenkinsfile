node {
    stage('Clone') {
        git url: 'https://github.com/giksone/Jenkins-helloword.git', credentialsId: 'github-pat'
    }

    stage('Build') {
        sh 'javac Main.java'
    }

    stage('Run') {
        sh 'java Main'
    }
}

