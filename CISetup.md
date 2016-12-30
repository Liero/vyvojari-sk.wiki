# Continuous Integration

Trigger: changes are pushed to `master` branch

Steps:
 1. Build solution
 2. Deploy to [test](http://vyvojari-sk-dev-97ed.azurewebsites.net)
 3. Deploy to [production](http://vyvojari-sk-dev.azurewebsites.net)


CI Setup:
 1. Create GitHub Project
 2. Create new Web App resource in azure portal
 3. OPTIONAL: upgrade service plan to standard in order to support multiple staging environments
 4. Create project in Visual Studio Team Services
 5. Setup Continuous integration for the Web App in Azure Portal using GitGub an VSTS
