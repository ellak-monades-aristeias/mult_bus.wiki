# Install GPS software

Install gpsd:

`sudo apt-get install gpsd gpsd-clients python-gps`

Stop previous gpsd:

`sudo killall gpsd`

Start the daemon:

`sudo gpsd /dev/ttyUSB0 -F /var/run/gpsd.sock`

Test that the gps works:

`cgps -s`