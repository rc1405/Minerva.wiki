## Step by step walkthrough of running the Minerva setup script<br />
### The script is started by running sudo python setup.py \*See INSTALL.md for more info\*<br />
<br />
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*<br />
\*                    Minerva-IDS Setup                   \*<br />
\*                                                        \*<br />
\* Please choose an install method:                       \*<br />
\*    1. StandAlone (Server, Agent and Receiver)          \*<br />
\*    2. Server/Receiver                                  \*<br />
\*    3. WebServer only                                   \*<br />
\*    4. Receiver Only                                    \*<br />
\*    5. Agent Only                                       \*<br />
\*    6. Database Only                                    \*<br />
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*<br />
\*><br />
**_Choose an installation Option.  The complete installation includes 3 parts, Webserver, receiver and agent.  The above options are combinations of the three_**<br /><br />
<hr>
Enter installation Directory: [/opt/minerva]<br />
**_Choose an installation Directory.  /opt/minerva is the default location, hit enter to accept.  The installation will check to see if a previous installation exists, which you will have the option to replace or start over._**
<br />
<hr>
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*<br />
\* Only use if you have an already configured minerva database in mongodb \*<br />
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*<br />
Connect to existing minerva database? [y/n] <br />
**_This option will allow you to connect to a database that is already setup.  This should only be used in a case where more receivers or webservers are added.  All other cases select n here_**<br /><br />
<hr>
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*<br />
\*               Setting up the Database                  \*<br />
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*<br />
Please enter database ip: [127.0.0.1]<br />
Please enter database port: [27017]<br />
**_Enter the IP and port information on how to connect to the database_**<br />
<hr>
\*\*\*\*IF AUTHENTICATION METHOD IS CHOSEN, IT MUST BE SETUP PRIOR TO RUNNING SETUP\*\*\*\*\*<br />
Use db authentication? Y/N [N]<br />
**_If Authentication is desired, it must be setup prior to running the setup.  The database name that is being used is minerva.  Refer to https://docs.mongodb.org/manual/core/authentication/ for more details.  Current methods supported are Password and Certificate Authentication_**<br />
<hr>
Database already exists, do you want to keep it? [N]<br />
**_This question only appears if N is selected at the question "Connect to existing minerva database? [y/n]".  Selecting N will drop the database so use with caution.  Y to this question differs than the previous one in that it will drop and recreate indexes as the indexes may change between different releases_**<br />
<hr>
Enter number of days to keep alerts: <br />
**_The number of days to keep alerts before they are expired from the collection.  There is not currently a built in way to archive the events before they are expired_**<br />
<hr>
Enter number of days to keep flow data: <br />
**_Similar to the question above, this one determines when flow data will be expired from the collection.  As with alerts, there is no built in method to archive before they are expired at this time._**<br />
<hr>
Enter number of minutes until each console session times out: 10<br />
**_Enter the number of minutes a session can be inactive before it is expired.  Session Tracking is accomplished in two ways.  One is through cherrypy's native session tracking.  The second is that there is a collection that stores the session and username to be referenced when adding comments and also for permissions.  This collection expires on the same frequency as cherrypy_**<br />
<hr>
Enter username of admin user to create: <br />
Enter password:<br />
Password:<br />
Re-enter password:<br />
Password:<br />
**_A user will be added under a few conditions.  First is all fresh installs will be prompted to add a user.  The second condition is if the option is selected to utilize an existing db.  The third is when connecting to an existing db and conditions to accept a previous user no longer applies.  Such as if the encryption or storing mechanism for passwords have changed. \*\*Note that there is no password requirements for this initial password since they have yet to be defined._**<br />
<hr>
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*<br />
\*               Setting up the web server                \*<br />
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*<br />
Enter hostname for webserver: <br />
**_Enter the desired hostname for the webserver.  This is what will show up in the certificate if one is not created externally._**<br />
<hr>
Enter IP Address to bind to: <br />
Enter Port for webserver to run on: [443]<br />
**_Enter the IP Address and port for the webserver.  The default port is 443 if no option is specified_**<br />
<hr>
Enter number of threads to respond to web requests: [8]<br />
**_Enter the number of threads or hit enter to accept the default of 8.  These are the threads that will be assigned to cherrypy to process web requests.  Also keep in mind that pcap request will tie up one of these threads until a response is received back._**<br />
<hr>
Enter full path of webcertificate to use (Will create one if none exists) [/var/lib/minerva/webserver/server.pem]<br />
**_Enter the full of existing certificate, or location to store self created one.  Press enter to accept the default of /var/lib/minerva/webserver/server.pem_**<br />
<hr>
Enter # of logon attempts before user is locked out: [3]<br />
**_Enter the number of times a user can attempt to log in before being locked out.  Note that there are currently no command line utilities to reset a password should the only user get locked out after installation.  So choose that password carefully_**<br />
<hr>
Enter minimum length for user passwords: [8]<br />
**_Enter the minimum number of characters a user needs to have in their password_**<br />
<hr>
Enter # of days a password is valid before needed to be changed: [90] <br />
**_Enter the number of days before a user needs to change their password.  After the password is expired the users will only be able to log into change their password until it is reset_**<br />
<hr>
Enter # of seconds to wait on a pcap request: [300]<br />
**_Enter the number of seconds to wait on a PCAP request from a sensor.  This will hold up one of the cherrypy threads until completed or timed out_**<br />
<hr>
Enter # of results to show in the console at a time: [5000] (15000 max)<br />
**_Enter the total number of events to return at once or press enter to accept the default of 5000.  This event count applies to everything that is pulled from the database.  Alert, flow, users, sensors, etc.  A max of 15000 is hard coded_**<br />
<hr>
Enter minimum # of lower case letters in a password: [2] <br />
Enter minimum # of upper case letters in a password: [2] <br />
Enter minimum # of numbers in a password: [2] <br />
Enter minimum # of special characters in a password: [2] <br />
**_The above questions are relating to password strength requirements.  Choose the minimum amount in each category that users must have._**<br />
<hr>
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*<br />
\*              Setting up the event receiver             \*<br />
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*<br />
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*<br />
\* The next IP and Port is what will listen for events    \*<br />
\*   This is the combination that will be required for    \*<br />
\*   setting up Agent Forwarders.                         \*<br />
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*<br />
Enter IP Address to listen on: <br />
Enter port to listen on: <br />
Do you want to add more ports? [y/n] <br />
**_Enter the IP address and port that the event receiver will listen for events on.  There can be multiple ports per IP address, and multiple IP addresses that have a process bound to so there is no default to select.  Remember these combinations when configuring the Agent Forwarders.  This information is what will be used as the destination_**<br />
<hr>
How many threads do you want to process events? <br />
**_Enter the number of threads to process events.  This process will receive and format the events to be passed onto the insertion threads_**<br />
<hr>
Do you want to add another IP? [y/n] <br />
**_Enter Y if you would like to add more IP addresses to bind to when listening for events_**<br />
<hr>
Enter number of seconds to timeout on a single receive thread: [20]<br />
**_Enter the number of seconds you want a process to receive events for in a given session_**<br />
<hr>
Enter number of processes you want to insert alerts: [4]<br />
**_Enter the number of threads that will be inserting events into the database.  The events sort and insert into the appropriate collection_**<br />
<hr>
Enter max number of events to insert at a time: [500]<br />
Enter max seconds to wait before inserting events: [20]<br />
**_Enter the number of events to insert at a time and the number of seconds to wait before inserting events.  If the max number of events is reached, they will be inserted before the time window._**<br />
<hr>
Enter full path of certificate to use (will create in this lcoation if it doenst exist): [/var/lib/minerva/receiver/server.pem]<br />
**_Enter the path of a externally created certificate, or a new certificate location.  If the certificate does not exist then one will be created once the process is started_**<br />
<hr>
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*<br />
\*  The next IP/port will be used to process pcap requests \*<br />
\*    from the webserver.  This will only be used for      \*<br />
\*    webserver communications                             \*<br />
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*<br />
Enter IP Address to listen for pcap requests from the webserver: <br />
Enter Port of Receiver to list for pcap requests for: [10009]<br />
**_Enter the IP Address and port to listen for PCAP Requests on.  The default port is 10009.  This socket will receive PCAP requests from the webserver.py process and then request the appropriate sensor for the information_**<br />
<hr>
Enter number of threads to process pcap requests: [4]<br />
**_Enter the number of threads to process PCAP requests.  The default is set to 4, hit enter to select it.  This means four concurrent pcap requests will be carved and sent back at a given time_**<br />
<hr>
Enter number of seconds to wait for a pcap request, Should be the same as webserver value: [300]<br />
**_Enter the number of seconds to process a PCAP Request.  Once this threshold is reached, the sensor will send back what it has been able to find_**<br />
<hr>
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*<br />
\*                  Setting up the agent                  \*<br />
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*<br />
<hr>
Enter name of sensor: sensor<br />
**_Enter the name of the sensor.  This is what it will show up in the console as_**<br />
<hr>
Enter full pathname of sensor certificate (One will be created if it doesn't exist): [/var/lib/minerva/agent/agent.pem]<br />
**_Enter the path name of the agent certificate to be stored or hit enter to select the default /var/lib/minerva/agent/agent.pem.  I do not recommend using an externally generated cert for this_**<br />
<hr>
Enter full pathname of log file to send in: <br />
**_Enter the name of a log file to tail and send in events.  This will be the suricata EVE log or snort fast log format_**<br />
<hr>
Enter alert type of log file: (suricata_eve,  snort_alert): <br />
**_Enter the log type.  suricata_eve for Suricata's EVE log or snort_alert for Snort/suricata fast log format_**<br />
<hr>
Enter full pathname of position file:<br />
**_Enter the full name of the position file to use.  This is just a file where the tailing process will keep track of its position.  Something along the lines of /tmp/eve.pos would suffice_**<br />
<hr>
Do you want to add more log files? [y/n] <br />
**_Enter y if you would like to add more files to watch.  Can additional EVE or fast logs_**<br />
<hr>
Enter full pathname of where to save server cert: [/var/lib/minerva/agent/server.pem]<br />
**_Enter the full name of where to store the server cert.  This is where the agent will store the configured Receiver's certificate.  If the receiver's certificate is changed then this file will need to be deleted_**<br />
<hr>
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*<br />
\* The Receiver IP And Port is where events will be forwarded to \*<br />
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*<br />
Enter IP address of receiver to send to: <br />
Enter destination port to send to: <br />
**_This is where you enter the IP and Port configuration that you entered under the Receiver's Listen IP settings.  This is where the agent will try to send its events.  This is also the only location that it will process PCAP requests for_**<br />
<hr>
Enter max # of events to send at once: [500]<br />
Enter max # of seconds to wait to send events (Will send earlier if max events is reached): [10]<br />
**_Enter the max number of events to send and the wait time or accept the defaults by hitting enter.  Like previously mentioned, the agent will send in events as soon as it has 500 or if it has events and 10 seconds has passed since the list batch_**<br />
<hr>
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*<br />
\*          Configuring Agent PCAP Requests               \*<br />
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*<br />
Enter max # of packets to return per request: [10000]<br />
**_Enter the maximum number of packets to carve per request.  Once the max is reached, the agent will return what it has already collected_**<br />
<hr>
Enter Max size(mb) of pcap files to return per reqeust: [20]<br />
**_Enter the number in Mb of the max size of a pcap file to return.  Once the size limit is reached, the agent will return what it has already captured_**<br />
<hr>
Enter Max # of pcap files to search through per request: [10]<br />
**_Enter the maximum number of files to search through for a given event.  Hit enter to accept 10 as the default._**<br />
<hr>
Enter max time in seconds past an event to grab packets for: [300]<br />
**_Enter the max time past a given event that the agent will attempt to grab PCAP for.  This only apply to requests for Alerts.  Request based on netflow will start and finish with the session_**<br />
<hr>
Enter prefix for pcap files: []<br />
**_Enter the prefix for the pcap files.  The process expects the epoch time to be within the filename.  Enter here what comes before it, or hit enter if there is no prefix_**<br />
<hr>
Enter suffix for pcap files: [.pcap]<br />
**_Enter the suffix for pcap files or hit enter to accept .pcap as the suffix after the epoch time._**<br />
<hr>
Enter complete path to base directory for pcap files: <br />
**_Enter the base directory of where to find pcap.  If pcap is stored in Days, minutes or hours, input closest parent directory.  For example, if I had pcap stored in the format of /opt/pcap/YYYY-DD-MM I would input /opt/pcap_**<br />
<hr>
Enter complete path of temp storage for pcap requests: <br />
**_Enter the directory of where to store temporary files while requests are being processed.  If the folder doesn't exist, setup will try to create it_**<br />
<hr>
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*<br />
\*  This next IP and port is the what the agent will listen to \*<br />
\*    for pcap requests from the receiver                      \*<br />
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*<br />
Enter ip address to listen for requests on: <br />
Enter port to listen for requests on: [10010]<br />
**_Enter the IP and port for where the agent will listen to PCAP requests from the receiver.  In most cases, this will likely be the management IP of the sensor_**<br />
<hr>
Enter number of threads to process requests: [4]<br />
**_Enter the number of concurrent PCAP requests a sensor can process at once_**