# Validations before opening a PR

Before any new PR is done, a test case should run following the steps described below:

1. Rename src/ to _src/
2. `$ npm run init`
3. Delete the new src/ and rename _src/ to src/
4. `$ npm run build`
5. Check configurations of `cdc-accelerator.preferences-center.com/` in `build/` including the imported JS files in the `webSdk.js` file and the `PreferencesCenter-Landing.js` screen-set
6. `$ npm start`
7. Check if features look okay in the preview and without errors in the console
8. `$ npm run deploy`
9. Validate if configurations on /build were correctly sent to CDC
10. Check the PR build result on jenkins https://onestrike.jaas-gcp.cloud.sap.corp/job/cx-servicesautomation/job/sap-customer-data-cloud-accelerator/view/change-requests/

# Development environment preparation

To start using Customer Data Cloud accelerator please do the following actions:
1. Clone this github repository to a local directory
2. Create a project with your preferred IDE (e.g. VSCode)
3. Install all project dependencies using the command `npm install`. It is assumed that you already have node and npm installed, if not please do it first
4. Define project configuration:
> Open or create the file **.env** and define the value of the properties USER_KEY and SECRET_KEY. These are the credentials used to access Cloud Data Customer console.
> Open or create the file **cdc-accelerator.json** and define the sites' info that you want to work with. See configuration chapter for details.
5. Execute the command `npm run update-sap-cdc-toolkit` to update the code of a dependency used to interact with Customer Data Cloud. This command will add the directory **cdc-accelerator/sap-cdc-toolkit** inside the project with the dependency source code.

At this point you are ready to start working on the Customer Data Cloud accelerator project or on a Customer Data Cloud's customer project.

# Create a new project to use sap-customer-data-cloud-accelerator
SAP data cloud accelerator is supposed to be used on a new project as a local development environment for SAP Customer Data Cloud. To be able to test it as such, it is possible to create a new project and install the local version, from the development branch, instead of using the version published on the npm registry. To do this execute the following steps:
 - open the terminal and go to the new project directory
 - execute the command `npm init`, to create a new CDC project
 - execute the command `npm install --save-dev <sap-customer-data-cloud-accelerator-local-path>`, to install the local version of the sap-customer-data-cloud-accelerator as a development dependency of the new project. For example: `npm install --save-dev ../sap-customer-data-cloud-accelerator`
 - execute the command `npx cdc setup`, to setup the new CDC project with needed dependencies and generate the configuration files out of the box, to be able to use the different tools

After the execution of the above steps, any change done on the sap-customer-data-cloud-accelerator development branch can be immediately tested on this new project.

# Working on a project
To start working on a project the first thing to do is to prepare the configuration file. The next section will explain the configuration content.

## Configuration file
An example configuration file is provided on the project root and is called **cdc-accelerator.json**. Its content is a JSON object which contains three sections that will be described on the next sections.
The following image shows an example of the content of the configuration file:  

```
  {
    "source": [
        {
            "apiKey": "4_Ch-q_qKrjBJ_-QBEfMPkKA"
        },
        {
            "apiKey": "4_tqmAZeYVLPfPl9SYu_iFxA"
        }
    ],
    "deploy": [
        {
            "apiKey": "4_Ch-q_qKrjBJ_-QBEfMPkKA"
        },
        {
            "apiKey": "4_tqmAZeYVLPfPl9SYu_iFxA"
        }
    ],
    "cache": [
        {
            "apiKey": "4_51rYFDhKRgNJdru9HSz0JA",
            "baseDomain": "cdc-accelerator.preferences-center.nescafe.com",
            "dataCenter": "eu1",
            "partnerId": 79597568,
            "partnerName": "SAP Customer Data Cloud"
        },
        {
            "apiKey": "4_DJV5S94zn_l7bYAKIvhqrA",
            "baseDomain": "cdc-accelerator.single-site.com",
            "dataCenter": "eu1",
            "partnerId": 10560275,
            "partnerName": "SAP Customer Data Cloud B2B"
        }
    ]
}
```

### source
The source property is mandatory to be filled by the user, it contains an array of objects that are related to sites. The JSON object contained in the source array can have the following properties:

* apiKey - mandatory property, its value is a string containing the api key of the site that we want to use in the project.
* features - optional property, its value is an array of strings. Each string contains the name of the feature that we want to have available to work on the specified site. If not provided all the features will be available. If provided an empty array no features will be available.

The `source` section will be used by the application to know which sites data will be collected and processed on the operations `init` and `reset`.

### deploy
The deploy property is mandatory to be filled by the user, it contains an array of objects that are related to sites. The JSON object contained in the deploy array can have the following properties:

* apiKey - mandatory property, its value is a string containing the api key of the site that we want to use in the project.
* features - optional property, its value is an array of strings. Each string contains the name of the feature that we want to have available to work on the specified site. If not provided all the features will be available. If provided an empty array no features will be available.

The `deploy` section will be used by the application to know which sites data will be updated during the operation `deploy`.

### cache
The cache property should not be edited by the user. It is generated by the application to store useful data that is time consuming to obtain. It contains an array of objects that are related to sites. The JSON object contained in the cache array can have the following properties:

* apiKey - its value is a string containing the api key of a site configured in the source or deploy properties.
* baseDomain - its value is a string containing the domain of the specified site.
* dataCenter - its value is a string containing the data center of the specified site.
* partnerId - its value is a number containing the partner id of the specified site.
* partnerName - its value is a string containing the partner name of the specified site.

The `cache` section will be used internally by the application.

## Operations

Customer Data Cloud accelerator offers some operations to be used by the user when working on a project, these are described next:
### init
  The init operation will read the data from the site(s) configured on file **cdc-accelerator.json**. 
  It creates a **src** directory and one to many subdirectories named with the site domain. Inside the subdirectories, is also created a directory, for each feature, that will have files containing feature related data.  
  This feature will only work if the **src** directory do not exists, otherwise it will show an error, saying that data already exists and to use the _reset_ operation to start from scratch. 
  These files in **src** directory are the ones to work with by the user.

### reset
  The reset operation will recursively delete the **src** directory and execute the _init_ operation.
### build
  The build operation will process the files, for each site and each feature, that exist on **src** directory and bundles them, in a way to be prepared to be sent to the Cloud Data Customer console. These processed files are stored in the **build** directory containing the same directory structure as the **src** directory
### deploy 
  The deploy operation will run the `build` command and then process the files, for each partner, site and feature, that exist on **build** directory and send its data to the Cloud Data Customer console, using its REST API.

[Sequence Diagram - Deployment](#sequence-diagram---deployment)

### start
  The start operation will start a local development server. This server will execute the file **src/index.html**, that uses the content of the **cdc-accelerator/preview** directory, to render the content of the **build** directory. This will allow local development and manual testing before deploying the data to the Customer Data Cloud's console

[More information on "preview"](#Preview)

### test
  The test operation will execute the unit tests implemented for each feature implemented on Customer Data Cloud accelerator

# Command line interface (CLI)
Besides the npm scripts a CLI can be used to execute all operations.  
The CLI is used by executing the command `npx cdc <operation>`.  
To quicky check the possible commands and options the `help` command should be executed:
```
    npx cdc help
```
The output will be something like:
```
Usage: npx cdc [options] [command]

A development environment for SAP Customer Data Cloud that enables the use of modern tools, such as JavaScript and source control.

Options:
  -V, --version     output the version number
  -h, --help        display help for command

Commands:
  start             Launch local server for testing using the preview functionality
  setup             Setup a new project after this dependency is installed
  init [options]    Reads the data from the cdc console of the sites configured
  reset [options]   Deletes the local folder and reads the data from the cdc console of the sites configured
  build [options]   Processes the local data and prepares it to be deployed to the cdc console
  deploy [options]  Deploys the local data to the cdc console on the sites configured
  help [command]    display help for command
```

It is possible to get help for a specific command, e.g:
```
    npx cdc help init
```
The output will be something like:
```
Usage: npx cdc init [options]

Reads the data from the cdc console of the sites configured

Options:
  -f, --feature [feature]  Single feature to be executed (choices: "PermissionGroups", "EmailTemplates", "Policies", "Schema", "SmsTemplates", "WebScreenSets", "WebSdk")
  -h, --help               display help for command
```

All CLI commands can be used during the development of the current project, except `setup` command.  

## Setup command
Setup command should only be used on a new project that have this CLI has an installed dependency.  
Setup will prepare the new project to be usable without manual tasks from the user. Setup will perform the following tasks on the new project:
- will add npm dependencies to package.json file and installs them, to be able to use the specified tools
- will generate npm scripts on package.json file, to be able to execute the required operations
- will generate jest configuration on package.json file, to be able to execute unit tests
- will generate tools' configuration files, for the tools to behave uniformely
- will generate .env file, for the user to set its own credentials
- will generate cdc-accelerator.json configuration file, the user just need to specify the sites he wants to work with
- will generate the preview file, that will allow to use the preview functionality
- will generate the .gitignore file and creates an empty git repository

When updating the dependency `@sap_oss/sap-customer-data-cloud-accelerator` it might be necessary to update the current project because it might have new dependencies, might need new configuration files, etc.  
After an upgrade, setup command will perform the following tasks on the new project:
- uninstall the dependencies added by the previous setup
- delete the configuration files generated by the previous setup, except the files .env, .gitignore and cdc-accelerator.json
- perform the steps described above as it was a fresh install, except creating an empty git repository

[Sequence Diagram - Setup](#sequence-diagram---setup)

# Architecture

## General Block Diagram
General visualization of the project architecture.

![general_block_diagram.png](https://github.com/SAP/sap-customer-data-cloud-accelerator/blob/main/docs/wiki/assets/technical-documentation/architecture/general_block_diagram.png)

## Detailed Block Diagram
A detailed look into the project architecture and all of its components.

![detailed_block_diagram.png](https://github.com/SAP/sap-customer-data-cloud-accelerator/blob/main/docs/wiki/assets/technical-documentation/architecture/detailed_block_diagram.png)

## Working Directory Structure
![Directory Structure](https://github.com/SAP/sap-customer-data-cloud-accelerator/blob/main/docs/wiki/assets/technical-documentation/directoryStructure.png)

## Sequence Diagrams

### Sequence Diagram - Setup
The process of creating a new project.

![sequence_setup.png](https://github.com/SAP/sap-customer-data-cloud-accelerator/blob/main/docs/wiki/assets/technical-documentation/architecture/sequence_setup.png)

### Sequence Diagram - Usage/Development
The process of developing using the project.

![sequence_development.png](https://github.com/SAP/sap-customer-data-cloud-accelerator/blob/main/docs/wiki/assets/technical-documentation/architecture/sequence_development.png)

### Sequence Diagram - Deployment
The process of deploying the local project to SAP CDC.

![sequence_deployment.png](https://github.com/SAP/sap-customer-data-cloud-accelerator/blob/main/docs/wiki/assets/technical-documentation/architecture/sequence_deployment.png)

# Features
There are two kind of features: partner features, which executes on partner level and site features, which executes on site level.
The next chapter will describe the site features.
## Partner Features

### PermissionGroups
This feature allows a user to change a partner's permission group and acl related data.

#### init
During the init operation the permission group's related data are obtained from a partner and stored in a JSON file in the directoru **src/<partner-name>/PermissionGroups**.
The built-in permission groups (groups that start with the character '_') are removed, so the user can't modify those.
The file is called **PermissionGroups.json**, which contains the permission groups related data.

#### reset
During the reset operation the **PermissionGroup** directory, will be refreshed with the permission group set data of the partner. More detailed the **PermissionGroup** directory, of the partner that is configured on the configuration file, will be deleted and then it is executed the init operation.

#### build
During the build operation the permission groups are simply copied from the **src** directory to the **build** directory, maintaining the directory structure.
There is no need to perform any transformation on the files.

#### deploy
During the deploy operation the permission group files are read from the **build** directory and its content is sent to the selected partner console using it's REST API.

#### ACLs
This feature allows a user to change a partner's acl related data.

##### init
During the init operation the acl related data are obtained from a partner and stored in a JSON file in the directoru **src/<partner-name>/PermissionGroups/Acl**.
Inside the directory ACL, the number of files will be equal to the number of acl's a partner has, except the build-in acl's, those are removed when writing to the files, so the user can't modify them.
The file is called **<aclID>.json**, each file will have the ACL for it's aclID.

##### reset
Since the acl's are inserted on the directory of the permission groups, the reset used on the feature Permission Groups already refreshes the directory **src/<partner-name>/PermissionGroups** so there's no need for any reset method.
After the user chooses to have make a reset operation, the init is triggered on the permission group feature and the acl init is also triggered.

##### build
During the build operation the acl files are simply copied from the **src** directory to the **build** directory, maintaining the directory structure.
There is no need to perform any transformation on the files.

##### deploy
During the deploy operation the acl files are read from the **build** directory and its content is sent to the selected partner console using it's REST API endpoint.

## Site Features
### Schema
This feature allows a user to change a site's schema related data.
#### init
During the init operation the schema related data is obtained from a site and stored on different files on directory **src/<partner-name>/Sites/<site-domain>/Schema**.
The files are called **data.json**, which contains the data schema related data; **profile.json**, which contains the profile schema related data; and **subscriber.json**, which contains the subscriber schema related data.  
The following image shows the schema related data on Customer Data Cloud console:
    
![Accounts Schema Editor](https://github.com/SAP/sap-customer-data-cloud-accelerator/blob/main/docs/wiki/assets/technical-documentation/accountsSchemaEditor.png)

#### reset
During the reset operation the **Schema** directory, of all sites that are configured on the configuration file, will be refreshed with the schema data of the sites. More detailed the **Schema** directory, of all sites that are configured on the configuration file, will be deleted and then it is executed the init operation.

#### build
During the build operation the schema files are simply copied from the **src** directory to the **build** directory, maintaining the directory structure.  
There is no need to perform any transformation on the files

#### deploy
During the deploy operation the schema files are read from the build directory and its content sent to Customer Data Cloud console using its REST API.

### Policies
This feature allows a user to manage a site's policy-related data.

#### init
During the init operation the policies are obtained from a site and stored on different files on directory **src/<partner-name>/Sites/<site-domain>/Policies**.
The files are called **policies.json**, which contains the policies related data. 

#### reset
During the reset operation the **Policies** directory, of all sites that are configured on the configuration file, will be refreshed with the policies data of the sites. More detailed the **Policies** directory, of all sites that are configured on the configuration file, will be deleted and then it is executed the init operation.

#### build
During the build operation the policies files are simply copied from the **src** directory to the **build** directory, maintaining the directory structure.  
There is no need to perform any transformation on the files

#### deploy
During the deploy operation the policies files are read from the **build** directory and its content sent to Customer Data Cloud console using its REST API.


### WebSdk
This feature allows a user to manage the web SDK data.

#### init
During the init operation the web SDK related data is obtained from a site and stored on a different file on the directory **src/<partner-name>/Sites/<site-domain>/WebSdk**.
The files are called **webSdk.json**, which contains the web SDK related data; 

#### reset
During the reset operation the **WebSdk** directory, of all sites that are configured on the configuration file, will be refreshed with the web SDK data of the sites. More detailed the **WebSdk** directory, of all sites that are configured on the configuration file, will be deleted and then it is executed the init operation.

#### build
During the build operation the web SDK files are simply copied from the **src** directory to the **build** directory, maintaining the directory structure.
There is no need to perform any transformation on the files

#### deploy
During the deploy operation the web SDK files are read from the **build** directory and its content is sent to the Costumer Data Cloud console using it's REST API.

### WebScreenSets
This feature allows a user to change a site's web screen sets related data.
#### init
During the init operation the web screen sets related data is obtained from a site and stored on different files on directory **src/<partner-name>/Sites/<site-domain>/WebScreenSets**.
A subdirectory is created for each web screen set with the same name as the web screen set. The files are called `<webScreenSet>.js`, which contains the javascript code of the web screen set; `<webScreenSet>.default.css`, which contains the style sheets code of the web screen set.
The following image shows the web screen set related data on Customer Data Cloud console:
    
![Web Screen Sets Editor](https://github.com/SAP/sap-customer-data-cloud-accelerator/blob/main/docs/wiki/assets/technical-documentation/webScreeenSetJavascript.png)

#### reset
During the reset operation the **WebScreenSets** directory, of all sites that are configured on the configuration file, will be refreshed with the web screen set data of the sites. More detailed the **WebScreenSets** directory, of all sites that are configured on the configuration file, will be deleted and then it is executed the init operation.

#### build
During the build operation the web screen set files that exists on the **src** directory are processed and bundled together in the **build** directory. The **src** directory can have several files, more than the initially created during the init operation. For example if the user wants to customize the css code, instead of changing the `<webScreenSet>.default.css`, he should create a new file `<webScreenSet>.custom.css` and during the build operation these files will be merged into a single file called `<webScreenSet>.css`. The same can happen with the javascript files, instead of adding lots of code into a single file, we can write the code in several modules, a file can import code from other files and during the build operation these files will be merged into a single file called `<webScreenSet>.js`.

#### deploy
During the deploy operation the web screen set files are read from the **build** directory and its content sent to Customer Data Cloud console using its REST API.

### EmailTemplates
This feature allows a user to change a site's email templates related data.
#### init
During the init operation the email templates related data is obtained from a site and stored in different files in directory **src/<partner-name>/Sites/<site-domain>/EmailTemplates**.
Two subdirectories are created for each email template: 
* locales - will contain several subdirectories, one for each email template, each one containing one or more translation files. The filename's pattern is `<locale>.json`.

The following image shows the project structure of the locales subdirectory:
![Locales project structure](https://github.com/SAP/sap-customer-data-cloud-accelerator/blob/main/docs/wiki/assets/technical-documentation/EmailLocalesProjectStructureSrc.png)

* templates - will contain one or more template files. The filename's pattern is `<emailTemplateName>.html`.

The following image shows the project structure of the templates subdirectory:
![Templates project structure](https://github.com/SAP/sap-customer-data-cloud-accelerator/blob/main/docs/wiki/assets/technical-documentation/EmailTemplatesProjectStructureSrc.png)

The following image shows the email templates related data on Customer Data Cloud console:
    
![Email templates on Customer data cloud](https://github.com/SAP/sap-customer-data-cloud-accelerator/blob/main/docs/wiki/assets/technical-documentation/EmailTemplatesOnCdc.png)

#### reset
During the reset operation the **EmailTemplates** directory, of all sites that are configured on the configuration file, will be refreshed with the email templates data of the sites. More detailed the **EmailTemplates** directory, of all sites that are configured on the configuration file, will be deleted and then it is executed the init operation.

#### build
During the build operation the email templates files that exists on the **src** directory are processed and bundled together in the **build** directory. 

Two subdirectories are processed, during the build operation, for each email template: 
* locales - which contain several subdirectories, one for each email template, each one containing one or more translation files.

The locale's files contains an JSON object with all the keys translated to the language of the file.
For example:
`{`
    `"FROM": "Someone <address@domain.com>",`
    `"SUBJECT": "Welcome",`
    `"GREETING": "Hi",`
    `"BYE": "Best regards",`
`}`
This means that each occurrence of the following template message `FROM`, in the email template, will be replaced with the string `Someone <address@domain.com>` and its content stored in the directory **build/<partner-name>/Sites/<site-domain>/EmailTemplates/<templateName>** on the file `<templateName>-<locale>.html`. A file will be generated per each locale of the email template with its content already translated.

The following image shows the project structure of the build subdirectory and the email template files:
![Build directory project structure](https://github.com/SAP/sap-customer-data-cloud-accelerator/blob/main/docs/wiki/assets/technical-documentation/EmailLocalesProjectStructureBuild.png)

* templates - will contain one or more template files.

The templates' files contains an HTML string with all the email template content.
For example:
`...`
`<td align="left"`
  `style="font-family: Arial,sans-serif;color: #60646c;text-align: left;font-size: 15px;">`
  `{{GREETING}}<br /><br />`
  `{{BYE}},<br />`
`</td>`
`...`
This means that each occurrence of the template message `{{GREETING}}`, will be replaced with the string `Hi` for the specific locale, in this case `en`.

The translation is done using the `mustache` dependency, for more details about the templates configuration see its [documentation page](https://www.npmjs.com/package/mustache). 

#### deploy
During the deploy operation the email templates' files are read from the build directory and its content sent to Customer Data Cloud console using its REST API.


### SMSTemplates
This feature allows a user to change a site's sms templates related data.
#### init
During the init operation the sms templates related data is obtained from a site and stored in different files in directory **src/<partner-name>/Sites/<site-domain>/SmsTemplates**.
Two main subdirectories are created for each SMS template type (otp and tfa):

**otp and tfa** - Each of these directories will contain two subdirectories: 

**globalTemplates and templatesPerCountryCode**, each one containing the respective translation files.

**globalTemplates** - This subdirectory contains the template files applicable globally. The filename pattern is <locale>.txt.

The following image shows Global templates structure:
![SMS globalTemplates structure](https://github.com/SAP/sap-customer-data-cloud-accelerator/blob/main/docs/wiki/assets/technical-documentation/GlobalTemplates.png) 

**templatesPerCountryCode** - This subdirectory contains directories for different custom cellphone codes, each containing the SMS templates specific to that country code. The filename pattern within these directories is <locale>.txt.

The following image shows templatesPerCountryCode structure:
![SMS templatesPerCountryCode structure](https://github.com/SAP/sap-customer-data-cloud-accelerator/blob/main/docs/wiki/assets/technical-documentation/TemplatePerCountryCode.png) 

**Default Language** - It is mandatory to define a default language for each directory, specifically for globalTemplates and templatesPerCountryCode. During initialization, the system retrieves files from the console. The filename pattern in these directories should follow the format <locale>.txt with an added "-default".

To make changes, it's necessary to append "-default" to the filename of the respective <locale>.txt and remove the "-default" from the previous default file. 
Only one default can be defined per directory.

The following image shows the sms templates related data on Customer Data Cloud console:
    
![Sms templates on Customer data cloud](https://github.com/SAP/sap-customer-data-cloud-accelerator/blob/main/docs/wiki/assets/technical-documentation/SmsTemplatesConsole.png)

#### reset
During the reset operation, the SmsTemplates directory, for all sites configured in the configuration file, will be refreshed with the SMS templates data of the sites. This involves deleting the **SmsTemplates** directory for each site and then executing the init operation again.

#### build
During the build operation, the SMS templates files that exist in the src directory are processed and bundled together in the build directory. This process involves two steps for each type of SMS template (otp and tfa):

The contents of the globalTemplates and templatesPerCountryCode directories are copied to the corresponding location in the build directory, preserving the structure and file names.
The template files are processed, and any template-specific content is replaced according to the corresponding locale or country-specific settings.

This build process ensures that all SMS templates are correctly prepared for deployment, with localized content and country-specific customizations appropriately applied.

The following image shows the project structure of the build subdirectory and the sms template files:
![SMS Build directory project structure](https://github.com/SAP/sap-customer-data-cloud-accelerator/blob/main/docs/wiki/assets/technical-documentation/SmsTemplatesDirectory.png) 


#### deploy
During the deploy operation, the SMS templates' files are read from the build directory, and their content is sent to the Customer Data Cloud console using its REST API.


## Preview

The preview mode is a feature of the accelerator tool that allows the users to see and test the changes in the local environment, without the need to deploy the data to the customer data cloud console. Currently, it supports two features: web screen sets and email templates.

To make it available execute the following command:
    npm run start
This will start an NGINX server, that will execute the **src/index.html** file and performs a build operation to generate the local files stored in the **build** directory and then loads them in a browser window.
If the **src/index.html** file do not exists a template file existing on **src/cdc-accelerator/templates/preview/index.html** will be copied to **src/index.html** and will be used.

To stop the server press the keyboard keys `ctrl + c`.

[Sequence Diagram - Usage/Development](#sequence-diagram---usagedevelopment)

### Menu
The menu can be used to navigate on the preview page. Alternatively, the user can change the url to navigate directly to a web screen set or email template and the menu will expand automatically to show the pretended resource.
The menu was implemented using the plugin `bs5treeview`.

The following image shows the preview menu options:

![Preview menu](https://github.com/SAP/sap-customer-data-cloud-accelerator/blob/main/docs/wiki/assets/technical-documentation/preview/previewMenu.png)

The menu contains 6 entries that will be described in the next sections.

#### Site selector
The site selector list is populated with the data present on the configuration file **cdc-accelerator.json**, more specifically, in the source section. A site selector entry contains the site domain followed by the partner name.
Selecting a site will reload the page to load the web screen sets and email templates from that site.

The following image shows the selector expanded:

![Site selector](https://github.com/SAP/sap-customer-data-cloud-accelerator/blob/main/docs/wiki/assets/technical-documentation/preview/previewApiKeySelector.png)


#### WebScreenSets
The WebScreenSets entry can be expanded to show all the site's web screen sets. Each web screen set can also be expanded to show all of its web screens. When clicking on a web screen its content is loaded in the right side of the page and the user can interact with the web screen to test its functionality.

The following image shows the entry WebScreenSets expanded:

![WebScreenSets](https://github.com/SAP/sap-customer-data-cloud-accelerator/blob/main/docs/wiki/assets/technical-documentation/preview/previewWebScreenSet.png)


#### EmailTemplates
The EmailTemplates entry can be expanded to show all the site's email templates. Each email template can also be expanded to show all of its locales. When clicking on a locale the email template is loaded in the right side of the page, with the specific locale and the user can interact with the email template to test its functionality.

The following image shows the entry EmailTemplates expanded:

![EmailTemplates](https://github.com/SAP/sap-customer-data-cloud-accelerator/blob/main/docs/wiki/assets/technical-documentation/preview/previewEmailTemplate.png)

#### Logout
The Logout entry will logout the user from the customer data cloud console.

#### Show Debug UI
The Show Debug UI entry will show a bar with some debug information

#### Enable Event Logger
The Enable Event Logger entry will enable gigya's logger. The browser console must be open the see the data.

### Architecture
The preview code is on directory **cdc-accelerator/preview**.
The preview function receives a JSON object as argument, with the following properties:
 - apiKey: apiKey to be used, by default it is used the apiKey from the preview URL
 - origin: the name of the section in the configuration files that will be used to load the sites' apiKeys. The default value is 'deploy'
 - useLocalWebSdk: boolean to decide if the web sdk file should be the local one or retrieved from the customer data cloud console. The 
default value is true
 - useLocalScreenSets: boolean to decide if the web screen sets data to load should be the local one or retrieved from the customer data cloud console. The default value is true
 - lang: The language of the web screen sets. The default value is 'en'.
 - filter: Filters the content that should be presented on the preview. It's an array of JSON objects, each object is a filter for a specific apiKey.

#### Filter

The filter argument allows the user to filter what (s)he wants to see, if no filter is specified all the data is shown.
The filter it's an array of JSON objects, each object is a filter for a specific apiKey. 
For example:
```
  [{
    apiKey: '1_2ABCDEFGHI345',
    screens: [{ screenSetID: 'PreferencesCenter-ProfileUpdate', screenID: 'gigya-update-profile-screen' }],
    emails: [ { emailID: 'codeVerification', languages: ['en'] } ]
  }]
```
In the example above the filter contains one filter for the api key '1_2ABCDEFGHI345'. All other api keys existing in the configuration file will have no filter active.
When selecting the example api key in the preview, only one web screen set and one email template will be displayed, due to the example filter configuration.

Another example of a filter configuration can be:
```
  [{
    apiKey: '1_2ABCDEFGHI345',
    screens: [
      { screenSetID: 'PreferencesCenter-ProfileUpdate', screenID: 'gigya-update-profile-screen' },
      { screenSetID: 'PreferencesCenter-Landing', screenID: 'gigya-login-screen' },
    ],
    emails: []
  },
  {
    apiKey: '*',
    emails: [{ emailID: 'doubleOptIn', languages: ['ar', 'en', 'pt-br'] } ]
  }]
```

In the example above the filter contains two filters, one for the api key '1_2ABCDEFGHI345' and another for all other api keys existing in the configuration file, due to the '*' in the apiKey property.
When selecting the api key '1_2ABCDEFGHI345' in the preview, two web screen sets and no email templates will be displayed. 
When selecting a different api key all web screen sets and one email template 'doubleOptIn' with the locales 'ar', 'en' and 'pt-br' will be displayed.

##### Testing

To test the Preview functionality the automation tool Cypress is used.
To start the test, go to the package.json, and there are two commands that are essencial to execute the cypress test, `"cypress:ci": "start-server-and-test start http://localhost:3000 cypress:stage"` and `"cypress:stage": "cypress run --browser chrome"`. What the first command will do is run the command `npm run start` so that the server can start, then while the server is running the command "cypress:stage" is used, what it will do is run cypress with the google chrome definitions through the terminal console.
The test consist in navigating through the menu, starting with the WebScreenSet feature and opening all the webScreenSet templates and clicking on the screenSet. Then the test will create a similar screenset and it will compare the created screenSet html with the screenSet that's in the localhost. It will do this with every webScreenSet Template.
After the webScreenSets are done, the test will automatically do the same for the EmailTemplates, opening each of the templates, reading the 'cdc-accelerator.json' file so it we could get the baseDomain and fileFolder and then comparing the html of the file with the html that is found on the localhost.

#### Classes

The preview functionality uses some core classes, like Gigya, Navigation and Configuration and feature classes, like WebScreensSets and EmailTemplates.
When adding a new feature class the following methods must be implemented:
 - isChanged: this function returns true if the feature needs to react to a change, false otherwise
 - onChanged: this function displays the content that should be presented to the user
 - getMenu: this function returns the menu data that should be presented to the user

##### Gigya
The Gigya class requests and loads the customer data cloud Web SDK. It makes available a global object called gigya.

##### Navigation
The Navigation class handles the URL hash and the sites to load. Each time the URL changes or a menu item is selected the Navigation class handles it. 

##### Configuration
The Configuration class reads the data from the configuration file.

##### WebScreenSets
The WebScreenSets class handles all the functionality regarding web screen sets. Reads the web screen set data files (javascript and css), displays the web screens sets and provides the web screen sets menu data.

##### EmailTemplates
The EmailTemplates class handles all the functionality regarding email templates. Reads the email templates data files, displays the email templates and provides the email templates menu data.

## Release
To release a new version was decided that, as pre-requisite, the code should be committed on the main branch.

To start the release process the user should open a terminal window, checkout the main branch and follow these steps:
1. execute unit and e2e tests
2. set the new version on package.json, package-lock.json
3. npm publish