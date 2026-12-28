pipeline {
  agent any
  parameters {
    string(name: 'COMPONENT_ID', description: 'Boomi Process ID')
    choice(name: 'ENVIRONMENT', choices: ['PROD_WINDOWS_API','Test'], description: 'Target Boomi environment')
    booleanParam(name: 'VALIDATE_ONLY', defaultValue: false, description: 'Stop after validation, no package/deploy')
    booleanParam(name: 'RUN_SONAR', defaultValue: true, description: 'Run Sonar scan before packaging')
    string(name: 'PACKAGE_VERSION', defaultValue: '', description: 'Leave blank for auto 1.0.<Jenkins Build Number>')
    string(name: 'DEPLOYMENT_NOTES', description: 'Package deployment notes')
  }
  environment {
    ACCOUNT_ID = credentials('boomi-training-account')
    BOOMI_AUTH = credentials('boomi-auth')
  }
  stages {
    stage('Resolve Environment') {
      steps {
        script {
          def envMap = [
            'PROD_WINDOWS_API': '0e70298a-1c02-4abe-a7ff-37b2d9321b6a',
            'Test': '373c7968-0c94-4a43-8eaa-4f83d981a4f6'
          ]
          env.RESOLVED_ENV_ID = envMap[params.ENVIRONMENT]
          echo "Target: ${params.ENVIRONMENT} Environment ID: (${env.RESOLVED_ENV_ID})"
        }
      }
    }
  stage('Fetch Boomi Component') {
  steps {
    powershell '''
      $pair = "$($env:BOOMI_AUTH_USR):$($env:BOOMI_AUTH_PSW)"
      $auth = [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes($pair))
      $headers = @{ Authorization = "Basic $auth"; Accept = "application/xml" }
      New-Item -ItemType Directory -Force boomi-components | Out-Null
      $uri = "https://api.boomi.com/api/rest/v1/$($env:ACCOUNT_ID)/Component/$($env:COMPONENT_ID)"
      Invoke-WebRequest -Uri $uri -Headers $headers -OutFile "boomi-components\\process.xml"
      [xml]$doc = Get-Content "boomi-components\\process.xml"
      Write-Host "Root: $($doc.DocumentElement.LocalName)"
      Write-Host "Name: $($doc.DocumentElement.GetAttribute('name'))"
      Write-Host "Type: $($doc.DocumentElement.GetAttribute('type'))"
      Write-Host "Namespace: $($doc.DocumentElement.NamespaceURI)"
      Get-ChildItem boomi-components
      Write-Host "--- process.xml START ---"
      Get-Content "boomi-components\\process.xml" -Raw | Write-Host
      Write-Host "--- process.xml END ---"
    '''
  }
}
 stage('Validate Boomi Component') {
  steps {
    powershell '''
      $ErrorActionPreference = 'Stop'
      [xml]$doc = Get-Content "boomi-components\\process.xml"
      [xml]$profile = Get-Content "BoomiSonarRules.xml"
      $nav = $doc.CreateNavigator()
      $violations = @()

      foreach ($rule in $profile.profile.rules.rule) {
        $key = $rule.key
        $priority = $rule.priority
        $expression = ($rule.parameters.parameter | Where-Object { $_.key -eq 'expression' }).value
        $message = ($rule.parameters.parameter | Where-Object { $_.key -eq 'message' }).value
        Write-Host "Checking $key [$priority]: $expression"

        $result = $nav.Evaluate($expression)
        $count = 0
        if ($result -is [bool]) {
          if ($result) { $count = 1 }
        } elseif ($result -is [System.Xml.XPath.XPathNodeIterator]) {
          $count = $result.Count
        } elseif ($result) {
          $count = 1
        }

        if ($count -gt 0) {
          $violations += "[$priority] $key : $message ($count match(es))"
        }
      }

      if ($violations.Count -gt 0) {
        Write-Host "VALIDATION FAILED: $($violations.Count) rule(s) violated"
        $violations | ForEach-Object { Write-Host $_ }
        exit 1
      }
      Write-Host "VALIDATION PASSED: No violations"
    '''
  }
}
    stage('Sonar Scan') {
      when { expression { params.RUN_SONAR } }
      steps {
        bat 'echo  HERE %WORKSPACE% && dir'
        script {
          def scannerHome = tool 'SonarScanner'
          withSonarQubeEnv('SonarCloud') {
            bat "\"${scannerHome}\\bin\\sonar-scanner.bat\" -Dsonar.projectKey=joydipakhuli_boomi-cicd -Dsonar.organization=joydipakhuli -Dsonar.sources=."
          }
        }
      }
    }
    stage('Create Boomi Package') {
      when { expression { !params.VALIDATE_ONLY } }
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
    stage('Deploy Boomi Package') {
      when { expression { !params.VALIDATE_ONLY } }
      steps {
        powershell '''
          $packageId = (Get-Content package.txt).Trim()
          Write-Host "Deploying Package: $packageId"
          $pair = "$($env:BOOMI_AUTH_USR):$($env:BOOMI_AUTH_PSW)"
          $auth = [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes($pair))
          $headers = @{ Authorization = "Basic $auth" ; "Content-Type" = "application/json" ; "Accept" = "application/json"}
          $body = @{ packageId = $packageId; environmentId = $env:RESOLVED_ENV_ID; notes = $env:DEPLOYMENT_NOTES} | ConvertTo-Json
          $response = Invoke-RestMethod -Uri "https://api.boomi.com/api/rest/v1/$($env:ACCOUNT_ID)/DeployedPackage" -Method Post -Headers $headers -Body $body -ContentType "application/json"
          $response | ConvertTo-Json
        '''
      }
    }
  }
  post {
    success {
      echo "SUCCESS: Component ${params.COMPONENT_ID} deployed to environment ${params.ENVIRONMENT}"
    }
    failure {
      echo "FAILED: Check Create Package / Deploy stage logs above"
    }
  }
}
