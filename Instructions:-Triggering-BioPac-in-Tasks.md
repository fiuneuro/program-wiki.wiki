# How to trigger BioPac in behavioral tasks in the scanner
Instructions by Katherine Bottenhorn

## E-Prime 
1. At the beginning of the experiment, in the inline script that sets up the output .txt:
```
Serial.WriteString "RR"
```
2. Immediately after scanner trigger, in the same inline script that syncs the timing with the scanner timing:
```
Serial.WriteString "FF"
```
3. After the task finishes: 
```
Serial.WriteString "00"
```
4. When setting up the experiment, the Serial device must be added to the experiment itself. The port number is COM2, the baudrate is 115200. When this device is added, it is automatically named "Serial", which is why the commands above are all `Serial.WriteString`.