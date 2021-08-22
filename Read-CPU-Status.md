# Read CPE Status

```
#!/usr/bin/python
class CPU_lib:
    def __init__(self):
        self.retval = str(subprocess.check_output(["ps", "-C","octoprint"]))
        self.processes = self.retval.split('\n')
        # get relevant row of octoprint and split line into values
        self.octoprint = self.processes[1].split()
        self.octoprint_pid = self.octoprint[0].strip()

    def get_PID(self):
        return self.octoprint_pid   

    def get_CPU_temp(self):
        self.temp = str(subprocess.check_output(["vcgencmd", "measure_temp"]))
        self.temp = self.temp[5:-3] + " °C"    
        return self.temp

    def get_CPU_data(self):
        self.retval = str(subprocess.check_output(["top", "-b","-n1", "-p"+self.octoprint_pid]).decode('utf-8'))
        self.lines = self.retval.splitlines()
        # Getting general CPU data
        self.CPU_values = self.lines[2].split(',')
        self.CPU_idle = str(self.CPU_values[3])[1:-3]  
        self.CPU_usage = str(round(100-float(self.CPU_idle),1)) + " %"
        # Getting 'Octoprint' related data
        # Octoprint CPU at index 8 and Octoprint MEM at index 9 
        self.octoprint_values = self.lines[7].split()
        self.octoprint_CPU = self.octoprint_values[8] + " %"
        self.octoprint_MEM = self.octoprint_values[9] + " MByte"
        
        self.CPU_temp = self.get_CPU_temp()

        return {"CPU_temp": self.CPU_temp, "CPU_usage": self.CPU_usage, "octo_CPU" : self.octoprint_CPU, "octo_MEM" : self.octoprint_MEM}

```