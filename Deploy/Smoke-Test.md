# Smoke test
This set of tests should be run after Bitnobi is deployed to a new server to verify that each Bitnobi service and component is working. This covers:
* signin, signout, user authentication
* visibility of dashboard
* workflow server and execution of workflow
* audit log server
* open policy engine
* python code in workflow
* Jupyter Notebook integration
* Watson integration
* backup and restore scripts

### 1. Direct browser to Bitnobi server
* verify that https: is being used and http: is denied
* no warnings about unsecure content.

### 2. Signin as admin user, 
* creating an admin user is part of deployment instructions. First user to signup becomes the administrator. 
* verify that admin functions enabled.
* verify that dashboard is visible
* signout and signin

### 3. create a workflow "audit log":  AuditLog -> Result
* verify that preview working correctly, 
* save and run workflow.
* verify that workflow runs to completion.
* open workflow, Apply AuditLog and look at preview to verify that workflow start/end recorded.

### 4. create a workflow "sharing test": Datasource -> Result
* verify that initially no datasources are available. 
* exit workflow editor, click on workflow named "audit log",
* click on "Attach Policies" button and use dialog box to select "Default Policy for Root User" and click "Save" button
* edit workflow "sharing test", delete old Datasource element and drag in a new one.
* "audit log" should now be available as a data source.

### 5. create a workflow "python test": AuditLog -> Python -> Result
* open Python editor, add in sample template
* press "Execute". should see output in console.
* press "Save", should exit back to workflow editor
* press "Apply Python". Preview should show two columns "name" and "id" with 2 rows.
* connect to Result and press "Apply"
* save and run workflow.
* verify that workflow runs to completion.

### 6. create a report "python test", using "python test" result set
* create a bar chart
* select "name" for x axis, "id" for y axis
* select "sum" for Metric
* should show justin as 1, john as 2.

### 7. create a Jupyter Notebook named "jupyter test"
* set Jupyter directory = "bitnobi"
* set Jypyter file name = "test.csv"
* set Workflow = "audit log test"
* submit
* press "Upload", 
* will get "pop up blocked", click on icon in browser address bard and select "Always allow pop-ups from xxxx", then press "done".
* refresh browser and press "Upload" again.
* this will open a new browser tab. Enter the following token value, then press "Log in":
6f04edc021ed3ffa7a44c9b4253c3f619530c42c96d98c32
* Jupyter notbook screen presented. Navigate to the "bitnobi" directory and verify that "test.csv" is present.
* log out of Jupyter Notebooks and close the "Jupyter Notebook" tab in the browser.

### 8. Upload to Watson Analytics (requires a Watson account & credentials)
* click on "Hello admin user" menu, select "Register Watson"
* enter your Watson credentials
* go to the "Watson Analytics" page
* click "Create New", enter the name "watson test" and workflow name "audit log test".
* press "Submit" and then "Upload"
* this should open a new browser tab with the Watson Analytics login page.
* enter your password and sign in.
* should now see your data uploaded into Watson Analytics

### 9. signout as admin.

### 10. Perform a Backup and Restore
* SSH to the server running Bitnobi.
* attach to the Bitnobi container and halt all Bitnobi processes with `pm2 delete all` but stay attached to the container and stay in directory /home/Bitnobi-V1.
* run `./bitnobiBackup.sh`. This will create a new sub-directory under "/home/Bitnobi-V1/backup" and use the current date and time in the subdirectory name.
* run `exit` to stop the container and return to host OS.
* remove the docker container with `docker rm demo.bitnobi.com:5043/bitnobi-xxx-2019-pilot`
* start up a new container as in previous deployment
run `./bitnobiRestore.sh` specifying the backup sub-directory that was created earlier. For example `./bitnobiRestore.sh backup/backup-20190503_1218`
* run `./startScript.sh`
* detach from the container and leave it running using the `CTRL-p CTRL-q` key sequence.
* go back to your browser session and refesh the page.
* login as admin user and verify that all previously created workflows are still present.



