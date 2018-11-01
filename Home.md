Welcome to the LinuxPOSDataBroadcaster wiki!

This is just a simple command line utility to send captured point of sale data over a network for the purpose of testing.

The initial thought was to have a Linux utility that could be cross-compiled to a Raspberry Pi to be used as a test device for other projects that are being worked on instead of using much more expensive devices.

It will implement the following command line arguments 

 _-a, I.P. Address to use_
 _-p, Port to use_
 _-P, Protocol to use tcp or udp_
 _-d, Data file location Path to data file_
 _-l, loop data file, Keep sending data in the data file until the EOF then repeat_
 _-h, Print this help file_
 _-v, echo Version Info_

 _Example usage LinuxPOSDataBroadcaster -a 231.0.0.1 -p 20001 -P udp -d test.dat -l_

             	    	

