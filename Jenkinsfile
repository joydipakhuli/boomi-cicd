pipeline {
  agent any
  parameters {
    string(name: 'COMPONENT_ID', description: 'Boomi Process ID')
    string(name: 'ENV_ID', description: 'Boomi Environment ID')
    string(name: 'PACKAGE_VERSION', defaultValue: '', description: 'Leave blank for auto 1.0.<Jenkins Build Number>')
  }
  environment {
    ACCOUNT_ID = credentials('boomi-training-account')
    BOOMI_AUTH = credentials('boomi-auth')
  }
  stages {
    stage('Create Package') {
      steps {
        powershell '''
          $pair = "$($env:BOOMI_AUTH_USR):$($env:BOOMI_AUTH_PSW)"
          $auth = [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes($pair))
          $headers = @{ Authorization = "Basic $auth" ; "Content-Type" = "application/json" ; "Accept" = "application/json"}
          $version = $env:PACKAGE_VERSION
if ([string]::IsNullOrWhiteSpace($version)) { $version = "1.0.$($env:BUILD_NUMBER)" }
Write-Host "Package Version: $version"
$body = @{ componentId = $env:COMPONENT_ID; packageVersion = $version } | ConvertTo-Json
          $response = Invoke-RestMethod -Uri "https://api.boomi.com/api/rest/v1/$($env:ACCOUNT_ID)/PackagedComponent" -Method Post -Headers $headers -Body $body -ContentType "application/json"
          $response | ConvertTo-Json
          $response.packageId | Out-File -Encoding ascii package.txt
        '''
      }
    }
    stage('Deploy Package') {
      steps {
        powershell '''
          $packageId = (Get-Content package.txt).Trim()
          Write-Host "Deploying Package: $packageId"
          $pair = "$($env:BOOMI_AUTH_USR):$($env:BOOMI_AUTH_PSW)"
          $auth = [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes($pair))
          $headers = @{ Authorization = "Basic $auth" ; "Content-Type" = "application/json" ; "Accept" = "application/json"}
          $body = @{ packageId = $packageId; environmentId = $env:ENV_ID } | ConvertTo-Json
          $response = Invoke-RestMethod -Uri "https://api.boomi.com/api/rest/v1/$($env:ACCOUNT_ID)/DeployedPackage" -Method Post -Headers $headers -Body $body -ContentType "application/json"
          $response | ConvertTo-Json
        '''
      }
    }
  }
  post {
    success {
      echo "SUCCESS: Component ${params.COMPONENT_ID} deployed to environment ${params.ENV_ID}"
    }
    failure {
      echo "FAILED: Check Create Package / Deploy stage logs above"
    }
  }
}
