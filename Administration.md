## Contents
1. <a href="#management">Organizational Management</a>
1. <a href="#on-boarding">On-Boarding a New User In</a>
1. <a href="#collaboration">Handling Collaboration Requests</a>
1. <a href="#web-enabling">Web-Enabling a Patient</a>
1. <a href="#auditing">Auditing Activity</a>
1. <a href="#permissions">Upgrading View Permissions</a>
1. <a href="#emr-user">Registering an EMR User</a>
1. <a href="#emr-upgrade">Testing an EMR Upgrade</a>

As an administrator, you will have access to additional functionality allowing you to onboard and support users, as well as manage organizations. If you have registered a user account (following the instructions found here), and you feel you should have administrative privileges, contact support@rangehealth.com.

<a name='management'/>

## Organizational Management

New users have the ability to sign up with RangeHealthPro at their own discretion, but to access any significant functionality they will need to be granted membership to an organization. If you are responsible for administrative duties for an organization, first ensure that the organization has been created in the application. Click 'Organizations' from the Navigation menu, then browse through the list of organizations.

<a href="images/lg/rh navigation bar.png">[[images/thumbnails/rh navigation bar_tn.jpg]]
_(Click for larger view)_ </a>
> Navigation bar, with 'Organizations' selected. The Navigation bar can be hidden with the hide/show button to the left of the search field in the toolbar.

***

If the organization does not exist, select 'Create a new organization' (top-right on Desktop).

<a href="images/lg/rh create new org.png">[[images/thumbnails/rh create new org_tn.jpg]]
_(Click for larger view)_ </a>
> Click this button to create a new organization. Found on the list of organizations.

***

Enter the name of the organization, and add an image that identifies the organization. If you do not already have an appropriate image, we recommend grabbing a screenshot of the organizational logo from their website.

<a href="images/lg/rh new org dialog.png">[[images/thumbnails/rh new org dialog_tn.jpg]]
_(Click for larger view)_ </a>
> Creating a new organization.

***

<a name='on-boarding'/>

## Inviting a New User

Select the newly created organization, and you will be presented with an option to 'Invite' a new user. Follow the steps to complete the invitation, and an email will be sent, informing the new user that they are now able to register.

Registered users can also request membership in existing organizations. When a request is made, a notification will appear in your toolbar.

<a href="images/lg/rh admin toolbar.png">[[images/thumbnails/rh admin toolbar_tn.jpg]]
_(Click for larger view)_ </a>
> A user's toolbar, displaying 21 new message notifications and 1 new request.

***

Click the _Bell_ icon, then select the dropdown menu to display the list of pending requests. Click on an entry in the list to display the details of the membership request.

<a href="images/lg/rh membership request.png">[[images/thumbnails/rh membership request_tn.jpg]]
_(Click for larger view)_ </a>
> A user's list of requests.

***

In the details, you will see the author and time of the request, along with text describing the purpose of the request. We highly recommend that the contents of the request contain a secret code or passphrase. The code/passphrase should then be exchanged via phone/SMS/email, etc. Using a code/passphrase and verifying it through a mechanism outside of RangeHealthPro will help to ensure the authenticity of the request.

When you receive a membership request, you can take one of the following three actions:
* Click 'Reject' if you feel the request is invalid, 
* Click 'Accept' to grant the request with minimal view permissions, or 
* Use the dropdown next to the 'Accept' button to allow membership and provide additional view permissions as described in the dropdown menu.

<a href="images/lg/rh membership request details.png">[[images/thumbnails/rh membership request details_tn.jpg]]
_(Click for larger view)_ </a>
> Displaying a request from Nelson Q Pearson, requesting membership to the Medisystem Pharmacy organization. The user has displayed the options for accepting the request with additional view permissions.

***

**Note:** In general, users should NOT require membership to more than one organization.

<a name='collaboration'/>

## Handling Collaboration Requests

Depending on your role in the organization, you may be responsible for granting access to specific patient records as well. In this case, you will want to connect directly with newly onboarded users. To do so, click 'Organizations' from the Navigation bar, select the organization, and click on the new user. In the user details dialog, click 'Connect'.

<a href="images/lg/rh connect user.png">[[images/thumbnails/rh connect user_tn.jpg]]
_(Click for larger view)_ </a>
> A user's details, with pending connection.

***

Once connected, users can request access to a patient's record by sending you a message (as described here). These messages will appear in your messaging inbox.

<a href="images/lg/rh message inbox 2.png">[[images/thumbnails/rh message inbox 2_tn.jpg]]
_(Click for larger view)_ </a>
> A user's messaging inbox.

***

Click on the message to read the full description. Should you require additional information, you can reply to the message here.

> For additional security, you can use a secret code or passphrase in this setting as well.

<a href="images/lg/rh message details.png">[[images/thumbnails/rh message details_tn.jpg]]
_(Click for larger view)_ </a>
> A message from Nelson Q Pearson, requesting access to a patient by name.

***

Should you wish to grant the user access to the patient record, search out the patient record (as described here), then click 'Refer' and issue the Collaboration Request. If you are not currently connected to the patient, you may need to Web-enable the patient first.

<a href="images/lg/rh request collaboration 2.png">[[images/thumbnails/rh request collaboration 2_tn.jpg]]
_(Click for larger view)_ </a>
> A user composing a collaboration request to Nelson Q Pearson, for a patient named 'Centre Stayner Medical'.

***

If you would like to remove a user from an organization, disable a user's access to a particular patient record, or if you have any other questions relating to membership and collaboration requests, contact us at support@rangehealth.com.

<a name='web-enabling'/>

## Web-Enabling a Patient

**Note:*** web-enabling is no longer required to provide access to a patient record. The process of web-enabling is now handled in the background the first time a patient record is viewed in the application.

When a RangeHealthPro user requires access to a patient's medical record, the patient must first be enabled for web access. Likely, the action of web-enabling a patient's record will be associated with a manual process that gains patient consent beforehand.

If you are an EMR-connected user, you can search for any patients in the EMR using the search box at the top of your screen. Type the patient name and then hit ENTER, we will perform an advanced search in the EMR to locate matching patients. Any results that are displayed below the search box while you are typing are already web-enabled and thus available for immediate display. 

<a href="images/lg/rh advanced search progress.png">[[images/thumbnails/rh advanced search progress_tn.jpg]]
_(Click for larger view)_ </a>
> An advanced search, fetching patient records matching 'surname' from a connected EMR.

***

**Note:** Advanced searches use EMR connectivity to find patient records that have NOT been web-enabled. As a result, these searches can take upwards of 60 seconds or more to complete.

The Advanced Search page will be displayed with any results from the EMR search. If you are permitted, clicking on the patient name will display a dialog through which you can web-enable the patient for online display.

<a href="images/lg/rh advanced search results.png">[[images/thumbnails/rh advanced search results_tn.jpg]]
_(Click for larger view)_ </a>
> Search results (fetched from the EMR) for the text 'tester'. All results are patient records that have not been previously web-enabled. 

***

**Note:** If you do not have an existing connection to the patient in the EMR (that is, you haven't made any entries on the record) then you will not have the option to web-enable the patient.)

<a href="images/lg/rh web enable.png">[[images/thumbnails/rh web enable_tn.jpg]]
_(Click for larger view)_ </a>
> An EMR user web-enabling the patient record for 'Tester SGBCHC'. Flipping the switch to 'Yes' confirms the action and starts the process of making the patient record available in RangeHealthPro. This action can take more than 5 minutes to complete.

***

<a name='auditing'/>

## Auditing Activity

Within the application, you can audit user activity to ensure the tools are being used appropriately. Select 'Organizations' from the Navigation menu, then choose an organization from the list that you administrate and click on the 'Audit' button (top-right on Desktop). You will be presented with a variety of options for generating an audit report.

<a href="images/lg/rh org audit.png">[[images/thumbnails/rh org audit_tn.jpg]]
_(Click for larger view)_ </a>
> A blank audit form.

***

Choose from the following actions to audit:
* **Logins**: Shows all logins for users in the organization.
* **Record Access**: Shows all records accessed for patients in this organization.
* **Notes**: By creator, shows all notes created by users in this organization. By patient, shows all notes created for patients in this organization.
* **Messages**: By author, shows all messages sent by users in this organization. By target, shows all messages received by users in this organization. By patient, shows all messages associated with patients in this organization.
* **Referral**: By author, shows all collaboration requests sent by users in this organization. By target, shows all collaboration requests received by users in this organization. By patient, shows all collaboration requests associated with patients in this organization.

<a href="images/lg/rh org audit type search.png">[[images/thumbnails/rh org audit type search_tn.jpg]]
_(Click for larger view)_ </a>
> Selecting an audit report type.

***

Once you have selected an action type, results will appear for today's date. To select an alternate date range, focus the 'Dates' field and select a start and end date for your report.

<a href="images/lg/rh org audit date range.png">[[images/thumbnails/rh org audit date range_tn.jpg]]
_(Click for larger view)_ </a>
> Selecting a start and end date for the report.

***

Updated results will appear below the search filters, displaying user information, timestamp, and any additional details/description relevant to the action type.

> Keep in mind: common action types in combination with large date ranges can generate lengthy search queries that take significant time to process and produce unwieldy result sets. Limit date ranges to 1-2 days whenever possible.

<a href="images/lg/rh org audit results.png">[[images/thumbnails/rh org audit results_tn.jpg]]
_(Click for larger view)_ </a>
> Sample report of all logins from September 6th to 13th. 

***

<a name='permissions'/>

## Upgrading View Permissions

There are a variety of reasons why you may need to change a user's view permissions within their organization. As mentioned previously, you can (and should, whenever possible) assign the appropriate view permissions when granting membership. If the incorrect view permissions were granted or the user's role has changed within the organization, these permissions can be changed. Users will, at times, self-identify as requiring additional permissions and you will receive a message (through RangeHealthPro or externally) requesting the change. In some cases, the message will clearly request additional view permissions; in others, the message will simply refer to the user being able to see too little (or perhaps too much) of a patient's record.

<a href="images/lg/rh message reply details.png">[[images/thumbnails/rh message reply details_tn.jpg]]
_(Click for larger view)_ </a>
> A user, indirectly requesting increased view permissions from their administrator.

***

To make a change to a user's view permissions, first select their organization from the list, then find the user's name in the list of the organization's members (using your browser's 'Find' function, if needed). From the 'Actions' menu next to the user, select 'Edit...'.

<a href="images/lg/rh org member action edit.png">[[images/thumbnails/rh org member action edit_tn.jpg]]
_(Click for larger view)_ </a>
> An administrator selecting 'Edit' from the list of organization members.

***

In the resulting dialog, if you would like to make any changes to a user's title with the organization, you can do that here. Otherwise, focus in on the 'Permissions' section of the dialog.

<a href="images/lg/rh org member edit dialog 2.png">[[images/thumbnails/rh org member edit dialog 2_tn.jpg]]
_(Click for larger view)_ </a>
> The member details for Nelson Q Pearson.

***

From the 'View privileges' dropdown, select one of the following levels:
* **Demographics only** is the default level, and provides the lowest level of access to the patient. 'Care-team' 
* **Profile** adds the patient's clinical summaries
* **Care-team notes** provides the lowest level of access to the notes section, offering Forms and notes created in the application.
* **Limited notes** provides an additional subset of notes from a connected EMR.
* **Full access** as the name implies, provides access to all information available from both the application and the connected EMR.

<a href="images/lg/rh member edit 2.png">[[images/thumbnails/rh member edit 2_tn.jpg]]
_(Click for larger view)_ </a>
> The list of available view permissions.

***

Additionally, a user can be assigned administrative rights from this dialog. NOTE: once admin privileges have been given, they cannot be revoked. If these privileges are assigned accidentally, contact support@rangehealth.com for assistance.

<a href="images/lg/rh member edit 3.png">[[images/thumbnails/rh member edit 3_tn.jpg]]
_(Click for larger view)_ </a>
> Setting Nelson Q Pearson's view permissions to 'Limited notes'.

***

<a name='emr-user'/>

## Registering an EMR User

When an EMR user registers in RangeHealthPro, it is critical that the two user account are associated with each other. Contact support@rangehealth.com and provide the user's full name, email address and EMR initials.

<a name='emr-upgrade'/>

## Testing an EMR Upgrade

Each and every EMR upgrade has the possibility of introducing behaviour that breaks RangeHealthPro functionality. As a result, each upgrade should be accompanied by a small test suite, focusing on the three (3) core features of the application.

* **Messaging:** Send a message through RangeHealthPro, to an EMR user account and verify the message is received in the EMR with the '@con' label and the appropriate 'Contact:' email or address book entry. Then, reply to the message in the EMR and verify the response is visible in RangeHealthPro
* **Searching:** Search a patient's name in the Advanced Search section, and ensure the appropriate patient(s) are found.
* **Record entries:** In the EMR, add a note to a medical record (for a patient previously web-enabled). Wait 15 minutes, then find the patient in RangeHealthPro and confirm the new note is present.

If these features are functioning properly, you can carry forward with the updated version of the EMR.