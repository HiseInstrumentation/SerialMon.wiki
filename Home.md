## Notes

1. When the utility is streaming to file, the local file is open and closed for each bit of data captured from the serial port. If the data coming in through the serial is received faster than the utility can open, write and close to the local file, I'm not sure what will happen.
1. To stop the program, you must press CTRL-C. There should be a more elegant way to do this.