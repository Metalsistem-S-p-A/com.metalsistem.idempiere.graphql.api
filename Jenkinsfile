pipeline {
  agent {
      label 'master'
  }

  options {
      timestamps()
  }

  stages {
    stage('Build') {
          steps {
              sh '''
                  mvn clean verify
              '''
          }
      }

    stage('Publish target') {
        // Copia il target fuori dal workspace (che Jenkins ripulisce): i pom degli
        // altri plugin lo leggono da ${repos.msplugins}/<nome>/target/. Il sed riscrive i
        // percorsi assoluti di local-artifacts.properties, che altrimenti puntano al workspace.
        steps {
            sh '''
                DEST=/var/lib/jenkins/p2-plugins/${JOB_BASE_NAME}
                mkdir -p "$DEST"
                rm -rf "$DEST/target"
                cp -r target "$DEST/"
                sed -i "s#=.*/#=$DEST/target/#" "$DEST/target/local-artifacts.properties"
            '''
        }
    }
  }
}
