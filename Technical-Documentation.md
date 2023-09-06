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

# Development environment preparation

To start using Customer Data Cloud accelerator please do the following actions:
1. Clone this github repository to a local folder
2. Create a project with your preferred IDE (e.g. VSCode)
3. Install all project dependencies using the command _npm install_. It is assumed that you already have node and npm installed, if not please do it first
4. Define project configuration:
> Open or create the file _.env_ and define the value of the properties USER_KEY and SECRET_KEY. These are the credentials used to access Cloud Data Customer console.
> Open or create the file _cdc-initializer.json_ and define the sites' info that you want to work with. See configuration chapter for details.
5. Execute the command _npm run update-sap-cdc-toolkit_ to update the code of a dependency used to interact with Customer Data Cloud. This command will add the folder _cdc-initializer/sap-cdc-toolkit_ inside the project with the dependency source code.

At this point you are ready to start working on the Customer Data Cloud accelerator project or on a Customer Data Cloud's customer project.

# Working on a project

Customer Data Cloud accelerator offers some operations to be used by the user when working on a project, these are described next:
1. ## init
> This operation will get the data from the site(s) configured on file cdc-initializer.json. 
  It creates a _src_ folder and one to many subfolders named with the site domain. Inside the subfolders is also created a folder for each feature that will have files containing feature related data.
  This feature will only work if the _src_ folder do not exists, otherwise it will show an error saying that data already exists and to use the _reset_ operation to start from scratch
  These files in _src_ folder are the ones to work with by the user.
2. ## reset
> This operation will recursively delete the _src_ folder and execute the _init_ operation.
3. ## build
> This operation will process the files for each site and each feature that exist on _src_ folder and bundles them in a way to be prepared to be sent to the Cloud Data Customer console. These processed files are stored in the _build_ folder that contains the same folder structure as the _src_ folder
4. ## deploy 
> This operation will run the _build_ command and then process the files for each site and each feature that exist on _build_ folder and send its data to the Cloud Data Customer console using its REST API.
5. ## start
> This operation will start a local development server. This server will execute the content of the _cdc-initializer/preview_ folder to render the content of the _build_ folder. This will allow local development manual testing before deploying the data to the Customer Data Cloud's console
6. ## test
> This operation will execute the unit tests implemented for each feature implemented on Customer Data Cloud accelerator