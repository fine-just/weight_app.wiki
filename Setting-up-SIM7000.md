# AT commands for SIM setup

All the following commands can be executed to setup the arduino by running the \arduino\src\SIM_setup_example.ino file.
Additional commands can be sent from the arduino Serial with the arduino\examples\at_commands.ino file.


Commands and description

* AT+IPR=19200

set baud rate


* AT+CGMM

module model

* AT+CGMR

firmware version

* AT+CGSN

imei code

* AT+CMNB=2

preferred order NB-IoT

* AT+CNMP=2

preffered mode selection automatic


* AT+CBANDCFG="NB-IOT",20

select band


* AT+COPS=?

available networks


* AT+COPS=1,2,"20205"

1nce roaming with vodafone


* AT+CLTS=1

receive network time updating


* AT+CGATT=1

attatch to gprs


* AT+CSQ

Signal strength
