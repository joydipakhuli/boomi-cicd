pipeline {
  agent any
  parameters {
    string(name: 'COMPONENT_ID', description: 'Boomi Process ID')
    string(name: 'ENV_ID', description: 'Boomi Environment ID')
  }
  environment {
    ACCOUNT_ID = 'PASTE_YOUR_ACCOUNT_ID_HERE'
    BOOMI_AUTH = credentials('boomi-auth')
  }
  stages {
    stage('Create Package') {
      steps {
        sh '''
          curl -s -u "$BOOMI_AUTH" -X POST "https://api.boomi.com/api/rest/v1/$ACCOUNT_ID/PackagedComponent" -H "Content-Type: application/json" -d "{\\"componentId\\":\\"$COMPONENT_ID\\",\\"packageVersion\\":\\"1.0.$BUILD_NUMBER\\"}" > package.json
          cat package.json
        '''
      }
    }
    stage('Deploy') {
      steps {
        sh '''
          PACKAGE_ID=$(jq -r .packageId package.json)
          curl -s -u "$BOOMI_AUTH" -X POST "https://api.boomi.com/api/rest/v1/$ACCOUNT_ID/DeployedPackage" -H "Content-Type: application/json" -d "{\\"packageId\\":\\"$PACKAGE_ID\\",\\"environmentId\\":\\"$ENV_ID\\"}"
        '''
      }
    }
  }
}
