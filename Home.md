# QuickStart: Building a ClaimCenter Add-on

This quickstart enables you to get started building your ClaimCenter add-on quickly. If you have any questions or require assistance with building your add-on, please contact <devc-partner-support@guidewire.com>.

- [Prerequisite Knowledge](#prerequisite-knowledge)
- [Accounts and User Access Requirements](#accounts-and-user-access-requirements)
- [Environment Setup](#environment-setup)
- [Build Your Add-on](#build-your-add-on)
- [Deploying Add-on Changes to the Sandbox](#deploying-add-on-changes-to-the-sandbox)
- [Test Example REST API](#test-example-rest-api)
- [Additional Resources](#additional-resources)


## Prerequisite Knowledge

To build an add-on, you should have a basic familiarity with the following topics:

* Java
* HTML5
* JavaScript 
    * The Guidewire SDK uses JavaScript `promises`. If you are not familiar with a `promise`, we suggest doing a quick review. Mozilla has a good [overview of JavaScript promises](https://developers.google.com/web/fundamentals/primers/promises).
* REST APIs / JSON
* Git (for source control)

**Note:** Expert knowledge of these topics is not required. Many tutorials are available on the public internet for each of these topics. Code examples are provided where possible, as well as the commands needed to build the add-on.

Before building your add-on, ensure you create a [scope document](https://github.com/Guidewire/devconnect-docs/blob/master/docs/DevConnectScope_Template_1.0.2.docx) describing your add-on functionality.



## Accounts and User Access Requirements

### Building an add-on requires the following three accounts:

**Note:** Guidewire is investigating a single sign-on (SSO) solution so you will only need to maintain a single account in the future.

Application|Description
---|---
GitHub|<ul><li>Source-code repository for your add-on</li><li>Documentation (this wiki)</li></ul>
Bintray|Distribution of:<ul><li>Guidewire SDK</li><li>Guidewire gwdc tool</li><li>JavaScript library</li></ul><span>Login access provided using your GitHub account. Guidewire provides an access key to use, via email.</span>
Okta|Manages your sandbox (test) ClaimCenter instances.


## Environment Setup

### Dependencies and Software

Before development, ensure you have the following software installed on your system:

* Latest version of the [Java 8 SDK](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html). See additional information regarding [Java SDK support](#java-sdk-notes).
* A [git client](https://git-scm.com/downloads). Ensure your git client is [configured for your add-on](#git-client-configuration).
* The latest version of the [Vendor Management Service Client](#vendor-management-service-client) for your operating system.
* You can use any Java IDE you prefer. Guidewire uses and recommends Intellij, and provides a build.gradle file that IntelliJ uses to configure the project.


#### Java SDK Notes

- Java 8 is recommended for the add-on, but since InsuranceSuite 8 uses Java 7, the add-on is restricted to using Java 7 features. Later versions of the Java SDK have not been thoroughly tested.
- The gradle build task provided is configured to prevent usage of Java features unavailable in Java 7.
- We recommend you use IntelliJ, and [configure it per our recommendations](Developer-Workflow). If you accidentally introduce a feature not supported by Java 7, the configuration should prevent you from compiling your project. 

**Note:** If you are using a different IDE, we recommend you configure the IDE like the [IntelliJ configuration](Developer-Workflow).


#### Git Client Configuration

[MFA access to your GitHub account](https://help.github.com/articles/configuring-two-factor-authentication) is required for access to the Guidewire organization and this page. 

##### Authenticate Your GitHub repo for your Client

Enable access to your GitHub repo from your git client by [authenticating your GitHub repo](https://help.github.com/articles/accessing-github-using-two-factor-authentication/#using-two-factor-authentication-with-the-command-line).

##### Clone your GitHub repo to your desktop

Guidewire provides you with a GitHub repo for your add-on, which contains the required basic scaffolding. It acts a _starter app_ so you can quickly get started and run your add-on. Use the repo to store your add-on source code.

To clone the add-on repo to your desktop:

1. Locate the welcome email sent by Guidewire. The email contains the link to the add-on GitHub repo.
2. Access the link to the GitHub repo and click the **Clone or download** button and copy the provided URL. **Note:** Select SSH if your git client requires SSH.

    ![cloneOrDownload.jpg](images/cloneOrDownload.jpg)

3. Open your command line application, and navigate to the location where you want to save your repo:
    `cd /PATH/TO/REPO/FOLDER`.

4. Clone your repo. Ensure you replace `<paste url>` with the URL from Step 2.
    `git clone <paste url>`

A copy of your starter project is now available locally. Familiarize yourself with the basic structure of the code. For more details, see the `README.md` file located in the root of your project folder.

#### Vendor Management Service Client

The Vendor Management Service (VMS) client is a binary package used to control the **ClaimCenter** sandbox instances we provide for you. For example, when your add-on is provisioned and you are ready to push it to a ClaimCenter sandbox, you use the VMS client.

###### Download the VMS Client

Download the latest version of the Vendor Management Service Client for your operating system.

1. Open your command line application, and navigate to the location where you have created your repo:
   ``` 
   cd /PATH/TO/REPO
   ```
2. Open the `gradle.properties` file and set your `Bintray` credentials by entering your `Bintray` username and the API Key that you received as part of the provisioning email.
   ```
   BINTRAY_USER=<your bintray user>
   BINTRAY_PASSWORD=<your API key>
   ```
3. Run the downloadVmsCli task 
- On Mac or Linux
  - ./gradlew downloadVmsCli
- On Windows 
  - gradlew downloadVmsCli

   This will download the appropriate version of the CLI to match your environment. The CLI will be downloaded to a    new ‘cli’ folder. 

    **Note For Linux and OS X:**       
    - Ensure your `gwdc` download did not append an extraneous file extension. Remove the file extension if necessary.
    - Run `chmod 775 gwdc` to ensure the file is executable.  

###### Using the VMS Client

The VMS Client:
- is a command line tool. Put it anywhere in your filesystem, as long as you can reference its path from the command line. **Note:** Adding the file location to your system PATH makes using the app easier.
- requires your OKTA credentials, which were created during the Guidewire signup process. Add your OKTA username and password to your computer's environment variables, to prevent re-typing them each time you use the VMS. Use the following commands to save your environment variables:

Platform|Username Command|Password Command
---|---|---
Mac / Linux Terminals|`export GWDC_USER=[your OKTA user name]`|`export GWDC_PASSWORD=[your OKTA password]`
Windows Terminals|`setx GWDC_USER [your OKTA user name]`|`setx GWDC_PASSWORD [your OKTA password]`

###### VMS Client Help
    
View available commands for the `gwdc` client using the following command: 
- `./gwdc help` (Mac / Linux Terminals)
- `gwdc help` (Windows Terminals)

For help about a specific command, append `-h` to the end of your command. For example:

- Mac / Linux Terminals:
    `./gwdc --vendor <vendor name>  --addon <addon name> list -h`

- Windows Terminals:
    `gwdc --vendor <vendor name>  --addon <addon name> list -h`

The console lists other options for the command. For example, specifying `-s started` to list environments that are running.

## Build Your Add-on

The starter app for your add-on is already functional. Guidewire will provide you with a [Bintray](https://bintray.com) account. You will receive a welcome email with providing you with access instructions and an _Access Key_. Ensure the starter app is working properly:

1. Log into your Bintray account and navigate to **Edit Profile** under the username menu:

    ![bintrayEditProfile.jpg](images/bintrayEditProfile.jpg)

2. Retrieve the API Key:

    1. Navigate to the **API Key** page from the left menu.
    2. Click **Show** to display the API Key.
    3. Copy the API Key and save it in a text document. You will need this to configure the project in the next step.

    ![bintrayApiKey.jpg](images/bintrayApiKey.jpg)

3. Open the `gradle.properties` file and set your Bintray credentials by entering your Bintray username and the API Key from Step 2.
```
BINTRAY_USER=<your bintray user>
BINTRAY_PASSWORD=<your API key>
```

4. Set up and build your project:

Using IntelliJ|Using Command Line
---|---
Import the Project as a Gradle project.<ol><li>Select **Use local gradle distribution**.</li><li>For **Gradle Home**, choose the location of your project.</li><li>Click **Finish**.</li></ol><p>Run the project.</p>|Navigate to your project folder (I.E. your local clone of the GitHub repo) <br>`cd /PATH/TO/PROJECT/FOLDER`.<br><br>Build the project:<br>`./gradlew build` (Mac / Linux Terminals)<br>`gradlew build` (Windows Terminals).

**Notes:**
- The first time you build the project, the dependencies from Bintray are downloaded.
- After the build completes, you may see a message saying *Deprecated Gradle features were used in this build, making it incompatible with Gradle 5.0*. Ignore this message; your project will still build and run.
- Click [here](https://bintray.com/docs/api/#_create_access_key) to learn about the process that Bintray recommends you follow when giving external users access to your Bintray account.


## Deploying Add-on Changes to the Sandbox

This section explains how to make changes to your add-on, build it, and push the changes to a sandbox ClaimCenter instance for testing. 

This example changes the label, for the [CreateServiceMenu](https://github.com/Guidewire/devconnect-docs/wiki/Claims+Servicing+Extension+Points+Catalog#createservicemenu) extension point. This label appears in the **Services** action menu and brings your order form into the ClaimCenter UI. (Refer the [adjuster-initiated service request](HOWTO-Implement-Adjuster-initiated-Service-Request) for context).

- [Change the Add-on and Build the Package](#change-the-add-on-and-build-the-package)
- [Push the Package to the VMS](#push-the-package-to-the-vms)
- [Deploy your Add-on](#deploy-your-add-on)
- [Push Source Code to Master and Auto-deploy to Dev](#push-source-code-to-master-and-auto-deploy-to-dev)


### Change the Add-on and Build the Package

1. Open the `src/main/gw/addon.properties` file in your project.
2. Change the `ep.createservicemenu.label` value to `My Service`:
    `ep.servicestatustab.label=My Service`

3. Save the file.
4. From the command line, ensure you are in the project folder. Then, build the package using the following Gradle command:
    `./gradlew :zip` (Mac / Linux Terminals)
    `gradlew :zip` (Windows Terminals)

When the zip successfully builds, the terminal output should look similar to this:
```
BUILD SUCCESSFUL in 0s
4 actionable tasks: 2 executed, 2 up-to-date
```

A new zip file named `addon-1.0.0-SNAPSHOT.zip` should be located under the `build/distributions/` folder.

### Push the Package to the VMS

Your new package (the zip file created in the previous section) contains your add-on changes. Push the package and deploy it to a ClaimCenter sandbox.

1. Using the command line, navigate to the gwdc (gwdc.exe if on Windows) client on your computer:
    `cd /PATH/TO/GWDC/FOLDER`

2. Push your package to the ClaimCenter sandbox. Replace `<vendor name>` and `<addon name>` with the vendor and add-on names, appropriate for your organization and add-on.
    Mac / Linux Terminals:
    `./gwdc --vendor <vendor name> --addon <addon name> up build/distributions/addon-1.0.0-SNAPSHOT.zip` 
    Windows Terminals:
    `gwdc --vendor <vendor name> --addon <addon name> up build/distributions/addon-1.0.0-SNAPSHOT.zip`

When your push is complete, the terminal output should look similar to this:
```
Packages:
  PackageNum-> 1; FileName-> 2018110922502827.zip; LastModified-> 1541803827
  PackageNum-> 2; FileName-> addon-1.0.0-SNAPSHOT.zip; LastModified-> 2018-11-09T15:18:26-08:00
```

Your package is now available in ClaimCenter and a new version number has been added for your package. Copy and save the highest `PackageNum` from the output. You will use this when you deploy your package.

**Note** The highest `PackageNum` from the output is a sequential number, which is incremented every time you push a package. The latest package number is "2", in the example output above.


### Deploy your Add-on

Your add-on can be deployed in three different environments: `dev`, `test`, and `demo`.

- [Retrieve List of Environments](#retrieve-list-of-environments)
- [Provision the Add-on](#provision-the-add-on)
- [Verify ClaimCenter Instance Start](#verify-claimcenter-instance-start)
- [Simultaneous Push and Deployment](#simultaneous-push-and-deployment)
- [Confirm the Add-on Changes in ClaimCenter](#confirm-the-add-on-changes-in-claimcenter)
- [Test the Add-on](#test-the-add-on)
- [Shut Down the Test Environment](#shut-down-the-test-environment)


#### Retrieve List of Environments

Retrieve a list of environments that you are currently running:
- Mac / Linux Terminals: `./gwdc --vendor <vendor name>  --addon <addon name> list`
- Windows Terminals: `gwdc --vendor <vendor name>  --addon <addon name> list`

**Note:**
- For help about a specific command, append `-h` to the end of a command. See [VMS Client Help](#vms-client-help) for more details.
- Appending `-s started` lists only the environments currently running.

Guidewire automatically provisions the `dev` instance during the on-boarding process. Therefore, if you are the first person to test an add-on for your organization, you will likely see only the `dev` environment running.

#### Provision the Add-on

Provision the package into the `test` environment using the information from [Push the Package to the VMS](#push-the-package-to-the-vms).

Mac / Linux Terminals:
```
./gwdc --vendor <vendor name> --addon <addon name> --env test provision --pkgNum <package number>
```

Windows Terminals:
```
gwdc --vendor <vendor name> --addon <addon name> --env test provision --pkgNum <package number>
```

**Note:** Provisioning a new package into a running instance (i.e., your test environment is already running) generates an error message. You need to do one of the following:
- Stop the environment using the `stop` command, then rerun the provision step.
- Force shutdown before the provisioning command by appending `-f` flag to the provisioning command.  

The provision command outputs the URL for the sandbox instance login. 

#### Verify ClaimCenter Instance Start

After the provision command, it takes a few minutes for your ClaimCenter instance to start.

To check if the ClaimCenter instance is running, do one of the following:
- Use the command `gwdc --vendor <vendor name> --addon <addon name> --env test health`
- Copy and paste the sandbox instance URL into your browser, to see if the login page loads. When the login page appears, log into ClaimCenter with the following credentials:

```
   user: aapplegate
   password: gw
```

#### Simultaneous Push and Deployment

To push and deploy your package simultaneously, you can combine the push and deployment commands:

```
gwdc --vendor <vendor name> --addon <addon name> --env test provision --pkgFile build/distributions/addon-1.0.0-SNAPSHOT.zip
```

#### Confirm the Add-on Changes in ClaimCenter

Your ClaimCenter instance already has a test user named `Andy Applegate`. This user has some auto claims already assigned to him. See [Using ClaimCenter](Using-ClaimCenter) for more details.

1. Click **Claims** in the left nav.
2. Click on a claim number, to open the claim.
3. Click the **Actions** menu.
4. Hover over **Service**. You should see the label **My Service**, which was specified in the [Change the Add-on and Build the Package](#change-the-add-on-and-build-the-package) section. 

Congratulations! You have successfully pushed your first change to a running ClaimCenter instance. 

#### Test the Add-on

When you select the **My Service** option, a test order form is displayed in an iFrame.

The test form has a **Create a Service Request** button. Clicking this button simulates form functionality when placing an order on your server (known as **ServiceRequest** in ClaimCenter). Clicking the button redirects you to the **Services** screen within ClaimCenter.

Your test add-on has been updated, pushed to the VMS, and deployed. Use this test add-on to develop a custom add-on.

#### Shut Down the Test Environment

Shut down the test environment:
```
gwdc --vendor <vendor name> --addon <addon name> --env test stop
```

**Note:** If you choose to use the force (`-f`) flag during provisioning and deployment, you do not need to stop the environment first. The `-f` flag forces a shutdown, deploy, and restart.


### Push Source Code to Master and Auto-deploy to Dev

This section describes how to deploy to the `dev` environment using GitHub's check-in and auto-deployment. 

1. In Terminal, ensure you are running commands in your project folder:
    `cd /PATH/TO/PROJECT/FOLDER`

2. Add the changes for the commit:
    `git add .`

3. Commit the changes in your local git repo:
    `git commit -m "Insert description of changes here"`
    
    For example:
    `git commit -m "changing the label for CreateServiceMenu EP"`
    
3. Push the changes to the `master` branch of your remote GitHub repo:
    `git push origin master`

	Pushing the commit triggers DevConnect, which uses a CI/CD process to:
	- automatically detect source code commits.
	- build a new package for your add-on.
	- automatically deploy your add-on to your `dev` instance.

	    **Note:** If your dev instance stopped for whatever reason, this process restarts it.

5. Your dev instance restarts after a few minutes. Find the URL for logging into your `dev` environment:
    `gwdc --vendor <vendor name> --addon <addon name> --env dev l -s started`

6. The command output includes the URL to the `dev` ClaimCenter instance. Copy and paste the `dev` instance URL into your browser to load the login page.
    **Note:** This URL is also be used in the [Text Example REST API](#text-example-rest-api) Section.


## Test Example REST API

An example REST API is provided with your starter add-on. For more information about implementing REST APIs, [see this topic](HOWTO-Implement-REST-for-Prefill).

### Sample REST Endpoint

Open the `src\main\java\<your java package path>\api\HelloWorldApi.java` project file. `<your java package path>` is specific to your project.
This file contains a simple "Hello world" example of a REST endpoint.

### Sample JerseyTest
    
A sample [JerseyTest](https://jersey.github.io/documentation/latest/test-framework.html) for this REST API is provided in the `src\test\java\<your java package path>\HelloWorldApiTest` file.
    
**Note:** We recommend you create JerseyTests for all REST APIs you expose. Refer to our recommendations in the [developer workflow](Developer-Workflow) for more information.

In IntelliJ|Using Command Line
---|---
<ol><li>Open the `HelloWorldApiTest` file.</li><li>Right click the file in the project window and select `Run 'HellowWorldApiTest'` from the menu.</li><li>In the bottom left test pane, you should see the output of the test (with a green checkmark).</li></ol>|In your root project folder, run the command:<br><p>Mac / Linux Terminals: `./gradlew test`</p><p>Windows Terminals: `gradlew test`</p>

#### Test `HelloWorldApi` in your browser.
    
1. Retrieve the ClaimCenter dev instance URL from the [Push Source Code to Master and Auto-deploy to Dev](#push-source-code-to-master-and-auto-deploy-to-dev) section, and paste it into a new browser window.
2. Change the URL
    1. Remove `cc/ClaimCenter.do` from the end of the URL.
    2. Append `cc/mktplace/<partner name>/<addon name>/helloworld/Bob`. Replace `<partner name>` and `<addon name>` with the values from the previous sections.

        **Note:** The last part of the path (`Bob`) is a parameter. Change it from `Bob` to any name, and the result should be reflected in the text returned in the next step.
    3. Load the URL. The text should return **Hello Bob!**.

## Additional Resources

Congratulations! You've reached the end of the QuickStart. Here are additional resources for learning about DevConnect and patterns used for developing add-ons:

- [High-level overview of DevConnect](DevConnect-Overview).
- [Interaction Patterns](Claims-Servicing-Interaction-Patterns) are supported workflows available for your add-on. This section helps you understand what is possible to build with the current version of DevConnect.
- We recommend starting with [Adjuster-initiated service request](HOWTO-Implement-Adjuster-initiated-Service-Request), which is probably the most critical pattern for developing add-ons.
- Reference our other [HOWTOs](Index-of-HOWTOs).

