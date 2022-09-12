Welcome to the Splunk wiki!


find / -name log4j*.jar
find / -name log4j-1.2.17.jar -delete
tar -zcvf destiantionfile.tar.gz filesthatneedstobeziped.name
scp username@server_ip:/path_to_the_remote_file username@server_ip:/path_to_destination_directory/
scp -r abc.conf user@10.223.16.70:/tmp/
:%s/<search_term>/<replace_term>/g

/opt/splunk/bin/splunk clean kvstore -app acn-cmdblite-data -collection ucmdb_server_collection
/opt/splunk/bin/splunk reload deploy-server -class serverclassname

/opt/splunkforwader/etc/system/local

inputs.conf				servername
server.conf				servername
deploymentclient.conf	fm name

Indexer : 9997
deploy-server : 8089
Splunk default port 8000
Splunk management port 8089
Splunk KV Store 8191

/opt/splunkforwarder/bin/splunk set deploy-poll 10.131.35.32:8089
/opt/splunkforwarder/bin/splunk set deploy-poll DeploymentServerIP:8089
restart splunk -- /opt/splunkforwader/bin/splunk restart
/opt/splunkforwarder/var/log/splunk/splunkd.log

/opt/splunk/bin/splunk restart

/opt/splunk/bin/splunk disable deploy-server

systemctl status splunk
service splunk status

/opt/splunkforwarder/bin/splunk status
/opt/splunkforwarder/bin/splunk clone-prep-clear-config

/splunk enable boot-start
./splunk restart
./splunk status
./splunk start --accept-license


Splunk Preference:
app local
app defualt
system local
system defualt

https://ts.accenture.com/sites/ApplicationOperationsPlatform/Public%20Document%20Library/Forms/AllItems.aspx?RootFolder=%2Fsites%2FApplicationOperationsPlatform%2FPublic%20Document%20Library%2FmyWizard360%5FStack%5FMonitoring%5FSuite%2FStack%20Monitoring%20App%20Releases&FolderCTID=0x0120001AE5EEAE7DDF42439CEB09EAAC8E3AAB&View=%7BA932FBDA%2D36EA%2D4C84%2DB147%2D6DA93F48EA94%7D

| eval object = "Self Triage SPL", counter = "SSLCertExpiry"

sh -- sh -- deployer se push karo to all sh
ui -- sh -- deployer se push karo to all sh
idx -- idx -- cluster master se push karo to all idx
data -- idx sh -- deployer se push karo to all sh, cluster master se push karo to all idx
