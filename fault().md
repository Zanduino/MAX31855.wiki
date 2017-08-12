***
faultCode = **fault();**  
***
This function returns 0 when no fault is detected in the MAX31855 setup, otherwise one of the following three possible error codes is set:

* 1 Thermocouple wire is not connected
* 2 Thermocouple is short-circuited to GROUND
* 4 Thermocouple is short-circuited to VCC (positive current)
***

### Example:
    MCP31855 device;
    ...
    device.begin();
    int32_t ambientTemperature = device.readAmbient();
    uint8_t faultCode = device.fault();
    if (faultCode) {
      Serial.print("Probe has error number ");
      Serial.println(faultCode);
    } // of if-then fault
    ...    
