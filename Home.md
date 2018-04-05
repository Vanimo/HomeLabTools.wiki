Welcome to the HomeLabTools wiki!

Haven't gotten around writing the readme file, so will dump some info here:

How to use:
Build the project. Run the .exe to get a dummy config file. Edit/add the servers you want controlled in the Config.xml, as well as the ping interval. You can run the exe with the -R command to make it run on the timer until ESC key is pressed. Using the -A command will set the servers to automatic fan speeds.

Currently the speed control is set as follows:

20 degC => 1560 RPM  
21 degC => 1680 RPM  
22 degC => 1800 RPM  
23 degC => 1920 RPM  
24 degC => 2040 RPM  
25 degC => 2520 RPM  
26 degC => 3120 RPM  
Automatic control at 27 and above.  

As semicolon-separated value:
* degC = received temperature (deg F is equivalent), the software should detect if it's degC or degF over the IPMI, but only if the received value includes the C/F character.
* dec. is the decimal value of the speed command, where hex. is the hexadecimal value used in the raw IPMI request.
* speed is the approximate speed the fans will have.

degC;degF;dec.;hex.;speed  
20;68;03;03;1560  
21;69,8;04;04;1680  
22;71,6;05;05;1800  
23;73,4;06;06;1920  
24;75,2;07;07;2040  
25;77;12;0C;2520  
26;78,8;17;11;3120  
27;80,6;22;16;3600  