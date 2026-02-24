# Overview:
The HNS-Client user journey describes how a vendor can get access to HNS-ESB and run HL7v2 transactions, through HNS-Client, from their POS (Point of Service) software. The following processes must be completed in order to successfully send and receive HL7v2 transactions:

1. [HNS-Client Installation](https://github.com/bcgov/moh-hnclient-v2/wiki/HNS-Client-User-Journey#hns-client-installation-steps)
1. [HNS-Client Registration ](https://github.com/bcgov/moh-hnclient-v2/wiki/HNS-Client-User-Journey#hns-client-registration)
## HNS-Client Installation
### HNS-Client installer prerequisite:
* In order to install and configure HNS-Client on a Windows operating system the hns-client-installer package must first be downloaded from https://github.com/bcgov/moh-hnclient-v2/raw/main/hnclient-installer/hns-client-installer.zip.
* Java 11 runtime environment is required. It is not bundled with with HNS-Client package.
* .NET Framework 4.6.1 or higher is required by WinSW. .NET 5 is recommended. This is pre-installed on windows 10, and windows 2016 and up.  It is supported on older versions of windows. It is not bundled with HNS-Client package.
* Client Id and client secret values from API Services are required. For more information on this step, please refer to [HNS-ESB API request steps](https://proactionca.ent.cgi.com/confluence/display/BCMOHAD/HNS-Client+user+journey#HNSClientuserjourney-HNS-ESBAPIrequest)
### Multi Instance Installation
Multiple instances of HNS-Client can be installed on the same machine but they must be made unique for each instance. This involves the following configuration for each required instance:
* As Windows service names must be unique each HNS-Client instance must be given a unique name. To do this edit the configuration file HNS-Client.xml. The "id" property has a default value of "HNS-Client". Change this property's value to a name that reflects your HNS Client instance purpose e.g. HNS-Client-test. Change the "name" and "description" properties also. 
* Ensure each instance is running on its own port. Configure a unique value for the "port" property application.properties.
* Ensure each instance is receiving requests on its own socket. Configure a unique value for the "server-socket" property application.properties.
* Configure each instance of the application for a specific use by connecting to the relevant HNS-ESB as detailed in https://github.com/bcgov/moh-hnclient-v2/wiki/HNS-Client-User-Journey#set-up-hns-client-to-point-to-the-required-hns-esb.
### HNS-Client installation steps:
1. Create a HNS-Client folder under the C drive and extract the hns-client-installer package to 'C:/HNS-Client'. (Note, if you intend installing multiple instances of HNS-Client on the same machine then a copy of the hns-client-installer package can be made for each instance required. Then configuration can be maintained in each, see sections titled "Multi Instance Installation" for more information.)
2. Open command prompt and go the the folder 'C:/HNS-Client' and execute the 'install' command to install HNS-Client as a windows service:
_HNS-Client.exe install._

![install](https://user-images.githubusercontent.com/79924447/169013065-1cf63d6e-8859-4ada-8109-e4441d83da28.png)

Keep the command prompt session open for step 4 command. Installation can be verified by looking for HNS-Client service in 'Services' as shown below:
![services](https://user-images.githubusercontent.com/79924447/169013373-928baf17-6f19-4b16-9d01-5e39a08bcf07.png)

3. To start HNS-Client as windows service execute 'start' command as: _HNS-Client.exe start_

![service-start](https://user-images.githubusercontent.com/79924447/169014530-5ede024b-c95a-40e6-b8e8-1ce69a84cd93.png)

Service status can be verified by looking for HNS-Client service in 'Services': 
![service-start-status](https://user-images.githubusercontent.com/79924447/169014540-836853df-adb5-4eda-b94f-78bac5df3d4c.png)

4. If service fails to start, Check HNS-CLIENT-err.log , HNS-CLIENT-wrapper.log

## How to uninstall HNS-Client service
1. Open command prompt and go the the folder 'C:/HNS-Client' and execute 'uninstall' command to install HNS-Client as windows service:
 HNS-Client.exe uninstall.

## HNS-Client Registration
The HNS-Client can be registered by requesting access to HNS-ESB.
### HNS-ESB API access request steps:
**Vendor requests access to the HNS-ESB via the API Gateway Portal**

1. Vendors logs-in to the [API Services Portal](https://api.gov.bc.ca/) 
2. Vendor selects the "For Developers" panel under "API Directory" to request access
3. The API Services Portal shows the list of available services 
4. Vendor selects HNSESB API from the API Directory listing
>       a. Vendor can view documentation section, which contains this User Journey, to get details about installing the new HNS-Client
>       b. As described earlier, the Vendor has to install the HNS-Client before it can be registered 
5. The API Services Portal then displays the "HNSESB API" service page from where access can be requested for the required environment. Available options are:
>       a. HNSESB API (Sandbox): This should be used to get access to the sandbox environment for UAT testing. Note, UAT testing must be done prior to connecting to Prod.
>       b. HNSESB API (Training & Conformance OR Production) Gold Cluster: This should be used when access to the Training and/or Conformance environments or Production access is required.
6. Vendor requests for access and is asked to fill in the following details 
>       a. Applications - Select "HNS-Client" 
>       b. API environment - Please select "sandbox" for UAT purposes and "prod" for Production 
>       c. Additional information - The expectation from the Vendor is to add organization id, Facility, Name of contact person and contact details etc.
7. Vendor clicks "Request Access" 
8. The API Services portal sends an email notification to the API-Owner
9. The Vendor clicks on the 'Generate Secrets' button and the API Services displays a Client ID and Client Secret 
>       a. Please copy this Client ID and Client Secret onto a notepad as they will be required to configure the HNS-Client successfully (after the request to access is approved) 

**API Owner approves the request for access:**

1. API Owner gets an email notification about and Access Request 
2. API-Owner logs on to the API Gateway Portal 
3. API-Owner selects the Namespace. In this context select 'HNS-ESB"
4. API-Owner selects Consumers to see the Access Requests
5. API-Owner selects the Access Request to review 
6. API-Owner reviews the request 
7. API-Owner provides the necessary permissions. In this context there is only 1 permission to provide 
8. API-Owner approves the request 
9. The API Gateway portal sends an email notification to the Vendor who requested access 
Screenshot of the email notification
![api-email](https://user-images.githubusercontent.com/79924447/169017063-28307e8e-4fcd-45b1-a9c8-c080c9052aa4.png)


## HNS-Client Setup and Configuration:
After installing HNS-Client as windows service and requesting access from through the API-Gateway, vendors need to configure the service as per following:

### Set up HNS-Client to point to the required HNS-ESB
By default the provided HNS-Client is configured to point to the production instance of HNS-ESB. For UAT testing this should be updated to point to the sandbox environment. To do this, application configuration properties must be updated in C:\HNS-Client\application.properties. The properties and their associated values for each environment are shown below. Note, if you switch environments you must update the corresponding values including the token endpoint, as show below.

| Environment  | hnsecure-hostname value  | Token Endpoint |
| ------------ | ------------- | ------------- |
| Sandbox      | hnsesb-sandbox.api.gov.bc.ca | https://common-logon-test.hlth.gov.bc.ca/auth/realms/moh_applications/protocol/openid-connect/token |
| Training     | hnsesb-trn.api.gov.bc.ca | https://common-logon-test.hlth.gov.bc.ca/auth/realms/moh_applications/protocol/openid-connect/token |
| Conformance  | hnsesb-vc1.api.gov.bc.ca | https://common-logon-test.hlth.gov.bc.ca/auth/realms/moh_applications/protocol/openid-connect/token |
| Production   | hnsesb.api.gov.bc.ca         | https://common-logon.hlth.gov.bc.ca/auth/realms/moh_applications/protocol/openid-connect/token |

### Multi Instance Installation - Application Configuration
Multiple installations of the HNS-Client on the same machine are possible. But each instance needs to read a Client ID and Secret pair specified as environment variables. The default environment variables names for these are:
* MOH_HNCLIENT_ID
* MOH_HNCLIENT_SECRET

When more than one instance exists the "client-env" application property must be set to indicate the instance. Then the client ID and secret will be taken from environment variables that have the value of "client-env" suffixed to them e.g. For Test set it to "TEST" and the env var names will be:
* MOH_HNCLIENT_ID_TEST
* MOH_HNCLIENT_SECRET_TEST

The "client-env" property is not set by default so the default environment variables names are used. If not left blank allowed values for "client-env" are: TEST, VC1, TRN, PROD.

Each instance can also then be configured to point to a different HNS-ESB using the value from the table in https://github.com/bcgov/moh-hnclient-v2/wiki/HNS-Client-User-Journey#set-up-hns-client-to-point-to-the-required-hns-esb.

By default HNS-Client receives requests on port 5555. This must be unique for each instance. The port is specified using the "server-socket" application property. It can be updated as required e.g. server-socket=6666.

### Configuration of the environment variables:
HNS-Client requires a Client ID and Secret pair. These are specified as environment variables. The following steps show how to set up these environment variables.
1.  Open a new Command prompt session by typing 'cmd' in windows search and run as an administrator:  
![cmd-as-admin](https://user-images.githubusercontent.com/79924447/169017560-7c872e20-65b7-4161-931d-8384583f5da3.png)
2. Change directory to HNS-Client directory, created earlier, by running command "cd C:\HNS-Client"                                                                               
3. Invoke the configuration batch file by running 'configure-hns-client.bat' and hit enter.
4. The process will prompt for Client ID. Enter the client id generated during API gateway registration and hit enter:
![Enter Client ID](https://github.com/bcgov/moh-hnclient-v2/assets/80367247/0d783483-7a20-4063-8971-38d445bd1b90)
5. The process will prompt for Client Secret. Enter the client secret generated during API gateway registration and hit enter: 
![Enter Secret](https://github.com/bcgov/moh-hnclient-v2/assets/80367247/c14a2ff6-c7c6-45ea-ac64-5001e82c8416)
6. The process will prompt the user for the installation type. This is to facilitate some cases where multiple instances of HNS-Client are required on the same machine. If you are not installing multiple instances enter '0'. Otherwise see https://github.com/bcgov/moh-hnclient-v2/wiki/HNS-Client-User-Journey#multi-instance-installation---environment-variable-setup for more details.
7. The process will inform the user of what environment variables were set. Users can close the command prompt session after this prompt.
7. Restart the HNS-Client from 'Services' for new client id and client secret to take effect. 
![restart](https://user-images.githubusercontent.com/79924447/169017914-4f13b904-967d-45c3-bcf2-a93098cf31ff.png)

### Multi Instance Installation - Environment Variable setup
Multiple installations of the HNS-Client on the same machine are possible. Each instance requires a unique environment variables pair. The configuration script allows these environment variables to be set with unique names for each instance of the HNS Client based on the menu selection below. 
![Configuration Menu](https://github.com/bcgov/moh-hnclient-v2/assets/80367247/45151c47-41d1-4e31-8e39-a5e2825c52e8)

Based on the entered value variable pairs will be created with the following names for the listed instances:
* Default
  * MOH_HNCLIENT_ID
  * MOH_HNCLIENT_SECRET
* Test
  * MOH_HNCLIENT_ID_TEST
  * MOH_HNCLIENT_SECRET_TEST
* Compliance
  * MOH_HNCLIENT_ID_VC1
  * MOH_HNCLIENT_SECRET_VC1
* Training
  * MOH_HNCLIENT_TRN
  * MOH_HNCLIENT_SECRET_TRN
* Production
  * MOH_HNCLIENT_PROD
  * MOH_HNCLIENT_SECRET_PROD

Note, matching environment configuration in the application as described in https://github.com/bcgov/moh-hnclient-v2/wiki/HNS-Client-User-Journey#multi-instance-installation-1 must also be made.

## Other Config - Whitespace trimming
Depending on the nature of any given client's point-of-service (POS) software that connects to HNS-Client to run HL7v2 transactions, the HL7v2 response messages may or may not require any additional whitespace characters (spaces, tabs, new lines and/or carriage returns) to be trimmed from the message body in order to be consumed properly by the POS software.

To accommodate all connected parties, there is an application property in HNS-Client to indicate if the message should be returned untrimmed from HNS Client. Trimming the message is the default behaviour and removes additional characters from the beginning and end of the message string. This includes carriage returns after the message content. As removing these caused an issue for some connected applications, this property was added to allow these connected partners preserve the message while at the same time not affecting connected partners that had already installed and successfully tested HNS-Client with trimmed messages.

The property defaults to 'false' (standard for most connected applictions) and the property can be ignored unless the missing carriage returns causes an issue for your connected application. If so, set it to true and all message characters including trailing carriage returns will be returned.

(located at the bottom of HNS-Client's application.properties)

**preserve-message=true**

As of February 2026, the only connected party that requires "preserve-message=true" in their HNS-Client configuration is BC Emergency Health Services (BCEHS) running their PC-DES application.

## HNS-Client connection verification steps:
Steps to run BATHL7 tool

1.Make sure HNS-Client is up and running( Check Services → HNS-Client)
![service-start-status](https://user-images.githubusercontent.com/79924447/169018135-9fa00e86-37fd-4273-bfca-ea009b20c3f8.png)

2.If service fails to start, Check HNS-CLIENT-err.log , HNS-CLIENT-wrapper.log.

3.Check logs/hnclient.log file to verify HNS-CLIENT started successfully on configured port(server-socket config in application.properties file) .
 
4.BATHL7 tool is bundled with HNS-Client package. In order to run BATHL7 tool, open command prompt and execute below command.
(Please find the latest hns-client-installer.zip in attachment.)

bathl7 input_file_name output_file_name client_address  port

Where :

input_file_name is the name of the input file  and its a mandatory parameter. 

output_file_name is the name of the output file and its a mandatory parameter.

client_address is the ip address of HNS-Client. Its an optional parameter. Default is 127.0.0.1

port is the port of the HNS-Client. Its an optional parameter. Default is 5555
![bathl7-run](https://user-images.githubusercontent.com/79924447/169018592-3cbd7070-fb80-4ae4-8ba2-a5e2b034dec7.png)

Running the tool will show below message on command tool
![bathl7-output](https://user-images.githubusercontent.com/79924447/169018617-639ffe1d-1af1-4981-b716-520a62bd5974.png)

Note: R031.txt sample request file which is bundled with HNS-Client installer package is for R03 client registry transaction and intended to be an example only. It may not succeed with a valid response. Please use valid request message for successful transaction.

## Troubleshoot
Common errors vendors can receive while running the Bathl7 tool.

1. Bathl7 tool failed to connect HNClient.
> Check HNClient service has started and running successfully on configured port.

2. Failed to connect remote server.
> Check if vendor is able to connect HNS-ESB . Ping HNS-ESB url (hnsecure-hostname) from the machine where HNClient is installed.

3. VLDT008E  The Client Facility and HL7 Sending Facility IDs do not match.
> The MSH segment of request message should have registered Client Id as sending facility id(MSH: segment 4).

4. TXFR029E  Encryption protocols failed with remote facility.
> This error can be caused by sending a wrong receiving facility id(MSH: segment 6). Receiving
 facilities are set for each environment. Please check with HNI team for valid receiving facility.

## Connecting POS with HNS-Client:
By default, HNS-Client runs on port number:8080 and socket number: 5555. If POS and HNS-Client are on same machine, then POS can connect to HNS-Client with host: 127.0.0.1 and port: 5555. For HNS-Clients installed on a separate machine, vendors can use the ip address of machine with HNS-Client instead of 127.0.0.1.


***

***

***
