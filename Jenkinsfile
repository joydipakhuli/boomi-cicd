pipeline {
  agent any
  parameters {
    string(name: 'COMPONENT_ID', description: 'Boomi Process ID')
    string(name: 'ENV_ID', description: 'Boomi Environment ID')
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
          $body = @{ componentId = $env:COMPONENT_ID; packageVersion = "1.0.$($env:BUILD_NUMBER)" } | ConvertTo-Json
          $response = Invoke-RestMethod -Uri "https://api.boomi.com/api/rest/v1/$($env:ACCOUNT_ID)/PackagedComponent" -Method Post -Headers $headers -Body $body -ContentType "application/json"
          $response | ConvertTo-Json
          $response.packageId | Out-File -Encoding ascii package.txt
        '''
      }
    }
    stage('Deploy') {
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
}
