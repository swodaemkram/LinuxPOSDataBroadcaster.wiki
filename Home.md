Welcome to the LinuxPOSDataBroadcaster wiki!
Changed the name to posclientemu (more descriptive accurate name)
This is just a simple command line utility to send captured point of sale data over a network for the purpose of testing.

The initial thought was to have a Linux utility that could be cross-compiled to a Raspberry Pi to be used as a test device for other projects that are being worked on instead of using much more expensive devices.

It will implement the following command line arguments 

*  -a, I.P. Address to use
*  -p, Port to use
*  -P, Protocol to use tcp or udp
*  -d, Data file location Path to data file
*  -l, loop data file, Keep sending data in the data file until the EOF then repeat
*  -h, Print this help file
*  -v, echo Version Info
*  -q, Quiet mode to prevent echoing program status when using & to put the program in the background
*  -R, Random delay between transmissions. For a more real-world testing.
*  Example usage posclientemu -a 231.0.0.1 -p 20001 -P udp -d test.dat -l

             	    	

