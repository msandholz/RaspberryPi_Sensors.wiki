# Read the WiFi-Parameters:

```
#!/usr/bin/python
class WiFi_lib:
    def get_IWLIST(self, matchCriteria, command):
        out = str(subprocess.check_output(["iwlist", "wlan0", command]))
        #self._logger.info(out)
        start = out.find(matchCriteria) + len(matchCriteria)
        end = start + out[start:].find("\n")
        return out[start:end]

    def get_Wifi_SSID(self):
        wifi_SSID = self.get_IWLIST("ESSID:", "scanning")
        #self._logger.info(wifi_SSID)
        return wifi_SSID

    def get_Wifi_Channel(self):
        Wifi_Channel = self.get_IWLIST("Channel:", "scanning")
        #self._logger.info(Wifi_Channel)
        return Wifi_Channel

    def get_Wifi_Signal(self):
        Wifi_Signal = self.get_IWLIST("Signal level=", "scanning")
        #self._logger.info(Wifi_Signal)
        return Wifi_Signal

    def get_Wifi_Quality(self):
        out = self.get_IWLIST("Quality=", "scanning")
        end = out.find(" ")
        x = out[:end].split("/")
        Wifi_Quality = str(round(float(x[0]) / float(x[1]) *100 )) + " %"
        #self._logger.info(Wifi_Quality)
        return Wifi_Quality

    def get_Wifi_Bitrate(self):
        Wifi_Bitrate = self.get_IWLIST("Current Bit Rate=", "bitrate")
        #self._logger.info(Wifi_Bitrate)
        return Wifi_Bitrate

    def get_Wifi_data(self):
        wifi_SSID = self.get_IWLIST("ESSID:", "scanning")
        wifi_Channel = self.get_IWLIST("Channel:", "scanning")
        wifi_Signal = self.get_IWLIST("Signal level=", "scanning")
        wifi_Quality = self.get_Wifi_Quality()
        wifi_Bitrate = self.get_IWLIST("Current Bit Rate=", "bitrate")

        return {"Wifi_SSID": wifi_SSID, "Wifi_Channel": wifi_Channel, "Wifi_Signal" : wifi_Signal, "Wifi_Quality" : wifi_Quality, "Wifi_Bitrate" : wifi_Bitrate}

```