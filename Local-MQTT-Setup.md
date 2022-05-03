Download and install a MQTT broker (https://mosquitto.org/)
Find the mosquitto configuration file(usually called mosquitto.conf) and make it identical to the file below(copy paste).

[mosquitto.txt](https://github.com/mandemmike/DENTHUB/files/8610871/mosquitto.txt)


The last line with the acl_file has to be identical with your local one. Mosquitto usually calls it aclfile.example, but in case it doesn't for you. Refactor the names and paths of the files.
Now find the acl_file(or what it is called on your system) and make it looks similar to the acl config file below.

[acl.txt](https://github.com/mandemmike/DENTHUB/files/8610872/acl.txt)

Now Cd the directory where you installed mosquitto(should be visible upon downloading and installing) and run the following command on your terminal/cmd
'mosquitto -c mosquitto.conf'.
If successful, your local MQTT broker will open up a MQTT protocol port on 1883 and a web socket on port 9001.