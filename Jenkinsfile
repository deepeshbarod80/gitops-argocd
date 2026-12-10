pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        // Use an address reachable from the Jenkins build agent.
        // From a Docker container, localhost points back to that container.
        ARGOCD_SERVER = 'host.docker.internal:YOUR_ARGOCD_NODEPORT'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Sync all applications') {
            steps {
                withCredentials([
                    string(
                        credentialsId: 'argocd-sync-token',
                        variable: 'ARGOCD_AUTH_TOKEN'
                    )
                ]) {
                    sh '''
                        set +x

                        # Keep --insecure only if your local Argo CD uses
                        # a self-signed TLS certificate.
                        argocd login "$ARGOCD_SERVER" \
                          --auth-token "$ARGOCD_AUTH_TOKEN" \
                          --grpc-web \
                          --insecure

                        argocd app sync \
                          geocentric-app \
                          heliocentric-app \
                          heliocentric-model-no-pluto-app \
                          --prune \
                          --timeout 600

                        argocd app wait \
                          geocentric-app \
                          heliocentric-app \
                          heliocentric-model-no-pluto-app \
                          --sync \
                          --health \
                          --timeout 600
                    '''
                }
            }
        }
    }
}