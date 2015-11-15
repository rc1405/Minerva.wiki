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
Enter number of threads to respond to web requests: [8]<br />
Enter full path of webcertificate to use (Will create one if none exists) [/var/lib/minerva/webserver/server.pem]<br />
Enter # of logon attempts before user is locked out: [3]<br />
Enter minimum length for user passwords: [8]<br />
Enter # of days a password is valid before needed to be changed: [90] 999999999<br />
Enter # of seconds to wait on a pcap request: [300]<br />
Enter # of results to show in the console at a time: [5000] (15000 max)<br />
Enter minimum # of lower case letters in a password: [2] 0<br />
Enter minimum # of upper case letters in a password: [2] 0<br />
Enter minimum # of numbers in a password: [2] 0<br />
Enter minimum # of special characters in a password: [2] 0<br />
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*<br />
\*              Setting up the event receiver             \*<br />
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*<br />
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*<br />
\* The next IP and Port is what will listen for events    \*<br />
\*   This is the combination that will be required for    \*<br />
\*   setting up Agent Forwarders.                         \*<br />
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*<br />
Enter IP Address to listen on: 172.31.17.40<br />
Enter port to listen on: 10008<br />
Do you want to add more ports? [y/n] n<br />
How many threads do you want to process events? 4<br />
Do you want to add another IP? [y/n] n<br />
Enter number of seconds to timeout on a single receive thread: [20]<br />
Enter number of processes you want to insert alerts: [4]<br />
Enter max number of events to insert at a time: [500]<br />
Enter max seconds to wait before inserting events: [20]<br />
Enter full path of certificate to use (will create in this lcoation if it doenst exist): [/var/lib/minerva/receiver/server.pem]<br />
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*<br />
\*  The next IP/port will be used to process pcap requests \*<br />
\*    from the webserver.  This will only be used for      \*<br />
\*    webserver communications                             \*<br />
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*<br />
Enter IP Address to listen for pcap requests from the webserver: 172.31.17.40<br />
Enter Port of Receiver to list for pcap requests for: [10009]<br />
Enter number of threads to process pcap requests: [4]<br />
Enter number of seconds to wait for a pcap request, Should be the same as webserver value: [300]<br />
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*<br />
\*                  Setting up the agent                  \*<br />
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*<br />
Enter name of sensor: sensor<br />
Enter full pathname of sensor certificate (One will be created if it doesn't exist): [/var/lib/minerva/agent/agent.pem]<br />
Enter full pathname of log file to send in: /var/log/minerva/minerva.log<br />
File /var/log/minerva/minerva.log does not exist, add it anyways? [y/n] n<br />
Enter full pathname of log file to send in: /var/log/suricata/eve.json<br />
File /var/log/suricata/eve.json does not exist, add it anyways? [y/n] y<br />
Enter alert type of log file: (suricata_eve,  snort_alert): suricata_eve<br />
Enter full pathname of position file:<br />
No Position file entered<br />
Enter full pathname of position file: /var/log/suricata/eve.pos<br />
Do you want to add more log files? [y/n] n<br />
Enter full pathname of where to save server cert: [/var/lib/minerva/agent/server.pem]<br />
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*<br />
\* The Receiver IP And Port is where events will be forwarded to \*<br />
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*<br />
Enter IP address of receiver to send to: 172.31.17.40<br />
Enter destination port to send to: 10008<br />
Enter max # of events to send at once: [500]<br />
Enter max # of seconds to wait to send events (Will send earlier if max events is reached): [10]<br />
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*<br />
\*          Configuring Agent PCAP Requests               \*<br />
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*<br />
Enter max # of packets to return per request: [10000]<br />
Enter Max size(mb) of pcap files to return per reqeust: [20]<br />
Enter Max # of pcap files to search through per request: [10]<br />
Enter max time in seconds past an event to grab packets for: [300]<br />
Enter prefix for pcap files: []<br />
Enter suffix for pcap files: [.pcap]<br />
Enter complete path to base directory for pcap files: /opt/pcap<br />
Pcap directory does not exist<br />
Do you want to configure anyways? [y/n] y<br />
Enter complete path of temp storage for pcap requests: /tmp/<br />
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*<br />
\*  This next IP and port is the what the agent will listen to \*<br />
\*    for pcap requests from the receiver                      \*<br />
\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*<br />
Enter ip address to listen for requests on: 172.31.17.40<br />
Enter port to listen for requests on: [10010]<br />
Enter number of threads to process requests: [4]<br />

