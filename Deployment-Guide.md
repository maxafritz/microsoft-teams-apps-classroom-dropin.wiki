Please go through the steps outlined below for a fresh deployment.
**Prerequisites**
To begin, you will need:
- Azure Active Directory
- Power Apps Studio
- Power Automate
- A valid SharePoint Online license and permission to create lists and store data
- A copy of the Classroom Drop-in app zip [package](https://github.com/OfficeDev/microsoft-teams-apps-classroom-dropin/archive/main.zip)

Table below lists the zip packages under /Deployment folder required during application set up:

|Component| Filename|Description|
|--|--|--|
|Classroom Drop-in App| ClassroomDrop-in.zip |Power Apps zip file for Drop-in app
|SharePoint List creation flow|CreateDropInSPLists.zip|Creates the lists necessary to hold the data in the app
|Inserting data from excel to share point Flow | ImportingDatasFlow.zip | Flow for inserting datas from Excel to SharePoint list
|Team name & Id Flow| GettingTeamName&IdFlow.zip |Flow to get TeamName and TeamIds

## Step 1: Azure AD

**Group**

- Setup or identify a Security Group(s) of users who will have access to use the app

- Setup or identify a Security Group(s) of users who will administer the app

**App Registration**

- Navigate to the App Registrations page in Azure AD and create a new registration

- Title your registration, and leave all the other options as default, and click Register.

- Go to API Permissions, and click Add a permission

- Select Microsoft Graph, and then Application permissions

- Add the following permissions:

-Sites.Manage.All

-Sites.ReadWrite.All

-TeamMember.ReadWrite.All

-Team.ReadBasic.All

-Directory.Read.All

-User.Read.All

- Click Grant admin consent

- Click Certificates & secrets

- Create a new client secret and note it’s value.

- Note the Directory and Application ID from the overview tab.

## Step 2: Create SharePoint site

- Sign in to [https://www.office.com/](https://www.office.com/), and then select SharePoint on left navigation bar.

- After navigating to SharePoint, select **Create site.**

[[/Images/DropInDeployment1.png|DropInDeployment1]]

- Select **Team site.**

[[/Images/DropInDeployment2.png|DropInDeployment2]]

- Enter name and description for your site.

[[/Images/DropInDeployment3.png|DropInDeployment3]]

- Select Next.

- Add additional owners for the site (optional).

- Select Finish.

## Step 3: Create SharePoint Lists

The app uses multiple lists to store its data. You can use the **CreateDropInSPLists** Power Automate, available from the downloaded package inside Flows folder, to automatically create these lists. The Power Automate creates the required lists and fields.

### Import the SharePoint List deployment flow

- Go to [https://flow.microsoft.com](https://flow.microsoft.com/).

- Select My flows from the left navigation pane.

- Select Import on the command bar.

- Upload **CreateDropInSPLists.zip** package.

- Under Related resources, add a SharePoint connection by selecting the Select during import link

- If you need to create a new SharePoint connection, select **+ Create new** in the **Import setup** pane.

_**Note:**_ A new tab/window will open to allow creating new connection keeping the existing tab open. Please do not close the existing tab.

- Select **New connection** on the command bar.

[[/Images/DropInDeployment6.png|DropInDeployment6]]

- Search for the SharePoint connector and click on +.

- Choose "Connect directly (cloud-services)"to connect to SharePoint online.

- Return to the tab where flow is imported and select the connection you just created.

[[/Images/DropInDeployment7.png|DropInDeployment7]]

- Select Save, this will close the flyout menu.

- Select Import.

### Edit the SharePoint List deployment flow

- After the import is done, go to My flows and refresh the list of flows.

- Select the newly imported flow, CreateDropInSPLists.

- Select Edit on the command bar.

- Open the 'Variable - Target Site for Lists' step card.

- Under Value, change the URL with your SharePoint site (e.g. [https://contoso.sharepoint.com/sites/DropIn](https://contoso.sharepoint.com/sites/DropIn)).

- Open the 'Variable - App name' card.

- For Value, enter the name of your app; by default, the name is Classroom Drop-in.

[[/Images/DropInDeployment8.png|DropInDeployment8]]

- Select Save.

### Run the SharePoint List deployment flow

- Click the back arrow to return to the detail screen for the CreateDropInSPLists flow.

- Select Run on the command bar.

_**Note:**_  _Check whether the flow is turned on or not, if its disabled then first turn it on by clciking on ellipse, after that run the flow_

- Select Continue, and then select Run flow

_**Note:**_  _You might receive an error stating that location services are required. If this occurs, allow location services to access Power Automate and refresh the page before trying again._

- Run usually takes 30-40 seconds. Refresh the page until the run status changes from running to Succeeded.

- Navigate to your SharePoint site and verify below SharePoint lists created by clicking on the gear icon in the top right > Site Contents. Please check if there are 6 SharePoint lists created (as shown in below screenshot).

[[/Images/DropInDeployment10.png|DropInDeployment10]]

_**Note:**_  

1.  _Open 'Active' list and click on 'Expiration' column > Column settings > Edit and turn on the 'Include Time' toggle button._

[[/Images/Active1.png|Active1]]

[[/Images/Active2.png|Active2]]

2.  _Repeat the same step for 'StartTime' column also.

**Indexing in SharePoint List for better performance**

Please follow below instructions for Indexing.

1. Navigate to your SharePoint List (url looks like  https://m365edu748418.sharepoint.com/sites/Classroom_DropIn)

2. Select Schools list and click on List settings (Right hand side of the screen)

[[/Images/DropIn_ListSetting.png|DropIn_ListSetting]]

3. After click on List Setting option it navigate to the setting screen ,Scroll down and select "Indexed Columns"

[[/Images/DropIn_ListS_IndxdCol.png|DropIn_ListS_IndxdCol]]

4. New Screen will open for Creating Indexes

[[/Images/DropIn_CreateIndex.png|DropIn_CreateIndex]]

5. Select Primary column(Title) for Indexing and click on Create button.

[[/Images/DropIn_CreateIndex01.png|DropIn_CreateIndex01]]

6. SharePoint will create index for selected column.

7. There are opton to create up to 20 indexes for each List.

[[/Images/DropIn_MultiIndexedCol.png|DropIn_MultiIndexedCol]]

_**Note:**_ _For every list select **Title** column for Indexing._

**Repeat same process for remaning lists.**

## Step 4: Import and set up the 'ImportingDatas Flow' Power Automate (Optional)

### Create Excel with proper data and save it in OneDrive.(A sample excel is attached in deployment folder Drop-inListDatas.xlsx)

### Modifying the Flow ZIP Package

Select ImportingDatasFlow.zip file - it is available under /Deployment/Flows
1. Navigate to your SharePoint site, and open up the List settings for the Schools list
	a. The URL should look like this: https://m365edu748418.sharepoint.com/sites/TestDrp/_layouts/15/listedit.aspx?List=%7B8af07276-8e0b-4b02-9809-20b2f7afb5a3%7D

	b. Note the List GUID, which is the text in between %7B and %7D at the end (in this example that would be 8af07276-8e0b-4b02-9809-20b2f7afb5a3 )

2. Navigate to your SharePoint site, and open up the List settings for the Timeslot list
	a. The URL should look like this: https://m365edu748418.sharepoint.com/sites/TestDrp/_layouts/15/listedit.aspx?List=%7B8deff760-4871-486c-a5fd-571cdc53eba3%7D

	b. Note the List GUID, which is the text in between %7B and %7D at the end (in this example that would be 8deff760-4871-486c-a5fd-571cdc53eba3 )

3. Open (not extract) the ZIP file

4. Open \Microsoft.Flow\flows\202bc30c-4b52-4a30-83c3-f26cf792b32b\definition.json in a text/code editor.

	a. Find and replace all instances of “https://m365edu748418.sharepoint.com/sites/TestDrp” with the URL of your **SharePoint site**.

	b. Find and replace all instances of “8af07276-8e0b-4b02-9809-20b2f7afb5a3” with the GUID from step 1b above.

	c. Find and replace all instances of “8deff760-4871-486c-a5fd-571cdc53eba3” with the GUID from step 2b above.

	d. Save the definition.json file locally on your computer.

5. Drag and drop the new definition.json file into the \Microsoft.Flow\flows\202bc30c-4b52-4a30-83c3-f26cf792b32b folder, and overwrite the existing one.

	a. Again, DO NOT try to extract and rezip. You must use this drag and drop method to maintain the integrity of the AIP package.

### Import the 'ImportingDatas Flow' Power Automate

- Go to [https://flow.microsoft.com](https://flow.microsoft.com/).

- Select My flows from the left navigation pane.

- Select Import on the command bar.

- Upload the **ImportingDatasFlow.zip** package - this is available under /Deployment/Flows.

- Add a SharePoint connection for the new flow by selecting the Select during import link and completing the form.

- If you need to create a new SharePoint connection, select Create new in the Import setup pane and follow the instructions as before.

### Edit the 'ImportingDatas Flow' Power Automate

- After the import is done, go to My flows and refresh the list of flows.

- Select the newly imported flow, ImportingDatas Flow

- Select Edit on the command bar.

- Select the trigger "List rows present in a table School" step card.

- Change the **File** with your data Excel

- Change the **table** with your data Excel table(tblSchools) name

[[/Images/DropInDeployment35_1.png|DropInDeployment35_1]]

- Select the trigger "List rows present in a table Timeslot" step card.

- Change the **File** with your data Excel

- Change the **table** with your data Excel table(tblTimeslots) name

[[/Images/DropInDeployment35_2.png|DropInDeployment35_2]]

- Select Save.

_**Note:**_ _If importing fails for some reason,then click on 'Save as a new flow' and fix the connections_

[[/Images/Error1.png|Error1]]

[[/Images/Error2.png|Error2]]

To add data to 'Teams' list, either you can manually add data or you can follow Step 5 to add data by running flow (which uses premium connector).
For manually adding data (to get TeamName and TeamId) follow below steps:

[[/Images/TeamsListId1.png|TeamsListId1]]
[[/Images/TeamsListId2.png|TeamsListId2]]
[[/Images/TeamsListId3.png|TeamsListId3]]

The portion of text marked in blue is the TeamId.

After adding TeamName & TeamId, map each team to their respective school ('School' Column) and teacher('Teacher' column) manually_

_**Note:**_ _The below 'GettingTeamName&Id' Flow uses premium connectors._

## Step 5: Import and set up the 'Getting TeamName&Id Flow' Power Automate (Optional)


### Modifying the Flow ZIP Package

Select GettingTeamName&IdFlow.zip file - it is available under /Deployment/Flows

1. Navigate to your SharePoint site, and open up the List settings for the Team list

	a. The URL should look like this: https://m365edu748418.sharepoint.com/sites/TestDrp/_layouts/15/listedit.aspx?List=%7Bb2368e6b-a157-4416-8194-220162d34234%7D

	b. Note the List GUID, which is the text in between %7B and %7D at the end (in this example that would be b2368e6b-a157-4416-8194-220162d34234 )

2. Open (not extract) the ZIP file

3. Open \Microsoft.Flow\flows\d552d3b1-f06d-4c99-9b37-cd0f7146d768\definition.json in a text/code editor.

	a. Find and replace all instances of “https://m365edu748418.sharepoint.com/sites/TestDrp” with the URL of your **SharePoint site**.

	b. Find and replace all instances of “b2368e6b-a157-4416-8194-220162d34234” with the GUID from step 1b above.

	c. Save the definition.json file locally on your computer.

4. Drag and drop the new definition.json file into the \Microsoft.Flow\flows\d552d3b1-f06d-4c99-9b37-cd0f7146d768 folder, and overwrite the existing one.

	a. Again, DO NOT try to extract and rezip. You must use this drag and drop method to maintain the integrity of the AIP package.

### Import the 'Getting TeamName&Id Flow' Power Automate

- Go to [https://flow.microsoft.com](https://flow.microsoft.com/).

- Select My flows from the left navigation pane.

- Select Import on the command bar.

- Upload the **GettingTeamName&IdFlow.zip** package - this is available under /Deployment/Flows.

- Add a SharePoint connection for the new flow by selecting the Select during import link and completing the form.

- If you need to create a new SharePoint connection, select Create new in the Import setup pane and follow the instructions as before.

### Edit the 'Getting TeamName&Id Flow' Power Automate

- After the import is done, go to My flows and refresh the list of flows.

- Select the newly imported flow, Drop In Flow

- Select Edit on the command bar.

- Select the trigger "Set Client Secret" step card.

- Change the **value** with Client Secret previously done during App Registration.

[[/Images/DropInDeployment_Secret.png|DropInDeployment_Secret]]

- Select the trigger "Set Application ID" step card.

- Change the **value** with Client ID previously done during App Registration.

[[/Images/DropInDeployment_Client.png|DropInDeployment_Client]]

- Select the trigger "Set Directory ID" step card.

- Change the **value** with tanent ID previously done during App Registration.

[[/Images/DropInDeployment_tenant.png|DropInDeployment_tenant]]

- Select the trigger "Apply to each" step card.

- Under Create item ,change the Site Adress with your SharePoint site Url and List Name to 'Teams' list.

- Select Save.

_**Note:**_  _This flow adds data to Title(TeamName/Class) and TeamID column in 'Teams' list. After running the flow please map each team to their respective school('School' column) and teacher('Teacher' column) manually_

## Step 6: Import and Set up the Classroom Drop-in

After all SharePoint Lists have been created, you can import the app and connect it to your new data sources.

### Modifying the PowerApps ZIP Package

Select ClassroomDrop-in.zip file - it is available under /Deployment/Power Apps

Due to some bugs in the import process of a PowerApp with flows tied to it that call an SPO list, we will need to modify the ZIP package. DO NOT unzip, modify the files, and rezip. This will result in a corrupt PowerApps package. Follow the below steps exactly:

1. Navigate to your SharePoint site, and open up the List settings for the Active list

	a. The URL should look like this: https://m365edu748418.sharepoint.com/sites/Classroom_DropIn/_layouts/15/listedit.aspx?List=%7Bc66072b5-953c-453e-8bd3-10d281910b3e%7D

	b. Note the List GUID, which is the text in between %7B and %7D at the end (in this example that would be c66072b5-953c-453e-8bd3-10d281910b3e

2. Open (not extract) the ZIP file

3. Open \Microsoft.Flow\flows\c1839949-7c7a-4e71-b9e1-22a77c2babb5\definition.json in a text/code editor.

	a. Find and replace all instances of “https://m365edu748418.sharepoint.com/sites/Classroom_DropIn” with the URL of your **SharePoint site**.

	b. Find and replace all instances of “c66072b5-953c-453e-8bd3-10d281910b3e” with the GUID from step 1b above.

	c. Save the definition.json file locally on your computer.

4. Drag and drop the new definition.json file into the \Microsoft.Flow\flows\c1839949-7c7a-4e71-b9e1-22a77c2babb5 folder, and overwrite the existing one.

	a. Again, DO NOT try to extract and rezip. You must use this drag and drop method to maintain the integrity of the AIP package.

### Import the app

- Sign in to [Power Apps](https://make.powerapps.com/).

- Select Apps from the left navigation pane.

- Select 'Import canvas app' on the command bar.

- Upload the ClassroomDrop-in.zip file.

- Complete the import setup for SharePoint Connection and Office 365 Users Connection by selecting the appropriate connections by using the Select during import hyperlink. You might have to create a [new connection](https://docs.microsoft.com/en-us/powerapps/maker/canvas-apps/add-data-connection) for Office 365 users and SharePoint, if it doesn't already exist.

- Select Import.

### Update the SharePoint connections

- After successful import, go back to the Apps.

- Select More commands (...) for the 'Classroom Drop-in' app.

- Select Edit from the context menu.

[[/Images/DropInDeployment12.png|DropInDeployment12]]

- Sign in or create any necessary connections, and then select Allow.

- Go to the data sources in the left pane.

[[/Images/DropInDeployment13.png|DropInDeployment13]]

- Click the "..." to remove existing SharePoint Lists inside the app, because they don't point to your current SharePoint site.

[[/Images/DropInDeployment14.png|DropInDeployment14]]

- Add the lists from your own SharePoint site. Start by searching for SharePoint in the search bar.

- Select SharePoint, and then choose a connection.

[[/Images/DropInDeployment15.png|DropInDeployment15]]

- Copy and paste the URL to your SharePoint site in the text field, and then select Connect.

[[/Images/DropInDeployment16.png|DropInDeployment16]]

- Select all the SharePoint Lists and libraries and then select Connect.

- From the File menu, select Save, and then select Publish.

## Step 7: Set up the 'Drop In Flow' Power Automate

This flow is called from within the Classroom Drop-in app.

- Go to [https://flow.microsoft.com](https://flow.microsoft.com/).

- Select My flows from the left navigation pane.

- Select Edit on the command bar.

- Select the trigger "Set Client Secret" step card.

- Change the **value** with Client Secret previously done during App Registration.

[[/Images/DropInDeployment22.png|DropInDeployment22]]

- Select the trigger "Set Application ID" step card.

- Change the **value** with Client ID previously done during App Registration.

[[/Images/DropInDeployment23.png|DropInDeployment23]]

- Select the trigger "Set Directory ID" step card.

- Change the **value** with tanent ID previously done during App Registration.

[[/Images/DropInDeployment24.png|DropInDeployment24]]

- Select the trigger "Set SPOSiteUrl" step card.

- Change the **value** with SharePoint Site which you have created for this App.

[[/Images/DropInDeployment26.png|DropInDeployment26]]

- Select Save.

## Step 8: Set up the 'Drop-in Extend Flow' Power Automate

This flow is called from within the Classroom Drop-in app.

- Go to [https://flow.microsoft.com](https://flow.microsoft.com/).

- Select My flows from the left navigation pane.

- Select Edit on the command bar.

- Select the trigger "Set Client Secret" step card.

- Change the **value** with Client Secret previously done during App Registration.

[[/Images/DropInDeployment22.png|DropInDeployment22]]

- Select the trigger "Set Application ID" step card.

- Change the **value** with Client ID previously done during App Registration.

[[/Images/DropInDeployment23.png|DropInDeployment23]]

- Select the trigger "Set Directory ID" step card.

- Change the **value** with tanent ID previously done during App Registration.

[[/Images/DropInDeployment24.png|DropInDeployment24]]

- Select the trigger "Set SPOSiteUrl" step card.

- Change the **value** with SharePoint Site which you have created for this App.

[[/Images/DropInDeployment26.png|DropInDeployment26]]

- Select Save.

## Step 9: Set up the 'Drop-in Cancel Flow' Power Automate

This flow is called from within the Classroom Drop-in app.

- Go to [https://flow.microsoft.com](https://flow.microsoft.com/).

- Select My flows from the left navigation pane.

- Select Edit on the command bar.

- Select the trigger "Set Client Secret" step card.

- Change the **value** with Client Secret previously done during App Registration.

[[/Images/DropInDeployment22.png|DropInDeployment22]]

- Select the trigger "Set Application ID" step card.

- Change the **value** with Client ID previously done during App Registration.

[[/Images/DropInDeployment23.png|DropInDeployment23]]

- Select the trigger "Set Directory ID" step card.

- Change the **value** with tanent ID previously done during App Registration.

[[/Images/DropInDeployment24.png|DropInDeployment24]]

- Select the trigger "Set SPOSiteUrl" step card.

- Change the **value** with SharePoint Site which you have created for this App.

[[/Images/DropInDeployment26.png|DropInDeployment26]]

- Select Save.


## Step 10: Sharing Power Apps

You need to share your Power Apps with relevant users in order to make the apps available to use. For guidance on sharing a canvas app, refer to this [article.](https://docs.microsoft.com/en-us/powerapps/maker/canvas-apps/share-app)

It is important that you share the apps with right users. As an example,

- Classroom Drop-in App can be shared with System leaders (principals, board directors, HoDs), who are responsible for managing Classroom Drop-ins.

## Step 11: Deploying Classroom Drop-in App to Microsoft Teams

Deploying the Classroom Drop-in App to Microsoft Teams is an easy way to promote adoption, centralize discussions, and amplify information across the organization. Once you have downloaded the app following the written instructions above, the steps below walk through the process to deploy it to Microsoft Teams.

### Download the Classroom Drop-in App from Power Apps Homepage

- Navigate to [https://make.powerapps.com](https://make.powerapps.com/)

- The Classroom Drop-in app should appear under "My Apps".

- Click the "..." to the right of the app name, then select the "Add to Teams" option.

[[/Images/DropInDeployment36.png|DropInDeployment36]]

- Click Download app.

[[/Images/DropInDeployment37.png|DropInDeployment37]]

- This will download a zip file which can be uploaded to Microsoft Teams in the next step, so save the file to a location you can remember and easily access.

### Add app to your Microsoft Teams app store

- Once the app has been downloaded from your Power Apps homepage as a zip file, open Microsoft Teams and navigate to the app store.

- Use the "Upload a custom app" function at the bottom-left. If you don't see Upload a custom app option it may mean that this option is disabled for your organization. Contact you team's administrator and follow instructions in the "Notes" section below.

[[/Images/DropInDeployment38.png|DropInDeployment38]]

- Click Upload for [Organisation Name].

- Upload the zip file you downloaded from Power Apps in the prior step.

[[/Images/DropInDeployment39.png|DropInDeployment39]]

- Once uploaded, the app appears in the app store.

[[/Images/DropInDeployment40.png|DropInDeployment40]]

### Pin the app to your personal Microsoft Teams app bar (any Microsoft Teams user)

Even if your Teams Admin has not taken steps to add this app to the Microsoft Teams app bar for your tenant, any user can add this app their personal app bar.

- Click the app from the app store.

- Click on 'Open' .

[[/Images/DropInDeployment41.png|DropInDeployment41]]

- Once the app icon appears on your app bar, right click the icon and select "pin". The app icon will remain on your app bar to provide you easy access, even after you navigate away from the app.

## Step 12: Updating flows for Deep-linking

- Go to [https://flow.microsoft.com](https://flow.microsoft.com/).

- Select My flows from the left navigation pane.

- Open 'Drop In Flow'

- Select the trigger "Set DropInAppUrl" step card.

- Change the **value** with URL (Obtain by opening the PowerApp in Teams (using a web browser)).

[[/Images/DropInDeployment25.png|DropInDeployment25]]

- Select Save.

- Repeat the above steps for 'Drop-in Extend Flow' and 'Drop-in Cancel Flow'.