## [Deploy to Azure China App Service via Visual Studio Code](#tab/visual-studio-code)

1. In Visual Studio Code, make sure to sign in to the account that has access to your hosting resources.

1. In Visual Studio Code, open the folder that contains the *Microsoft.SCIM.sln* file.

1. Open the Visual Studio Code integrated [terminal](https://code.visualstudio.com/docs/terminal/basics) and run the [dotnet restore](/nuget/consume-packages/install-use-packages-dotnet-cli#restore-packages) command. This command  restores the packages listed in the project files. 

1. In the terminal, change the directory using the `cd Microsoft.SCIM.WebHostSample` command

1. To run your app locally, in the terminal, run the .NET CLI command. The [dotnet run](/dotnet/core/tools/dotnet-run) runs the Microsoft.SCIM.WebHostSample project using the [development environment](/aspnet/core/fundamentals/environments#set-environment-on-the-command-line).

    ```dotnetcli
    dotnet run --environment Development
    ```

1. If not installed, add [Azure App Service for Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-azureappservice) extension.

1. To deploy the Microsoft.SCIM.WebHostSample app to Azure App Services, [create a new App Services](/azure/app-service/quickstart-dotnetcore?tabs=net60&pivots=development-environment-vscode#2-publish-your-web-app).

1. Set Visual Studio Code Azure account Environment to Azure China. Click settings, go to Extensions >> Microsoft Account >> Microsoft Sovereign Cloud. Select "Microsoft Sovereign Cloud" on the main pane to "ChinaCloud".

1. In the Visual Studio Code terminal, run the .NET CLI command. This command generates a deployable publish folder for the app in the bin/debug/publish directory.

    ```dotnetcli
    dotnet publish -c Debug
    ```

1. In the Visual Studio Code explorer, right-click on the generated **publish** folder, and select Deploy to Web App.
1. A new workflow opens in the command palette at the top of the screen. Select the **Subscription** you would like to publish your app to.
1. Select the **App Service** web app you created earlier.
1. If Visual Studio Code prompts you to confirm, select **Deploy**. The deployment process may take a few moments. When the process completes, a notification should appear in the bottom right corner prompting you to browse to the deployed app.

## [Configure the App Service](#tab/visual-studio-code)

1. Go to the application in **Azure App Service** > **Environment variables** and select **App settings** to add the *Token__TokenIssuer* setting with the value `https://sts.chinacloudapi.cn/<tenant_id>/`. Replace `<tenant_id>` with your Microsoft Entra tenant ID.

2. If you are looking to test the SCIM endpoint with [Postman](https://github.com/AzureAD/SCIMReferenceCode/wiki/Test-Your-SCIM-Endpoint) you should also add a setting named ASPNETCORE_ENVIRONMENT with the value of "Development".
