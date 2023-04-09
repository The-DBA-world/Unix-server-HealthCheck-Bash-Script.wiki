# Welcome to the Unix-server-HealthCheck-Bash-Script !


Trying to develop a script which can provide all necessary details from Unix Host. The script can provide Basic Health checks on UNIX system, which will be helpful in many ways.

The script does not need more space and it is very small and lightweight.

This script has been tested to run successfully on RHEL8/7/6, CentOS, SLES/SLED 15/12/11, Ubuntu 20/18/16 x86 and x86_64 bit architecture.

script will required to run using root user.

script execution 💯 

``/bin/bash server-healthcheck.sh``

``/bin/bash server-healthcheck_new.sh``

## Below are snipped code from the original script:

### Check for load average (current data)

```` shell
Bold="\x1b[1m"
Blink="\x1b[5m"
F_Cyan="\x1b[36m"
END='\033[0m'
D="============================================"
#------Check for load average (current data)-----#
echo -e "$D$D"
echo -e "${Bold}${Blink}${F_Cyan}Checking For Load Average on host${END}"
echo -e "$D$D"
echo -e "Current Load Average : $(uptime|grep -o "load average.*"|awk '{print $3" " $4" " $5}')"
echo -e "$D$D"
````

### Print top 5 Memory & CPU consumed process threads
```` shell
Bold="\x1b[1m"
Blink="\x1b[5m"
F_Cyan="\x1b[36m"
END='\033[0m'
RED=$'\e[31m'
D="============================================"
#------Print top 5 Memory & CPU consumed process threads-----#
echo -e "$D$D"
echo -e "${Bold}${Blink}${F_Cyan}Top 5 Memory Resource Hog Processes${END}"
ps -eo pmem,pid,ppid,user,stat,args --sort=-pmem|grep -v $$|head -6|sed 's/$//'
echo -e "\n${Bold}${Blink}${F_Cyan}Top 5 CPU Resource Hog Processes${END}"
ps -eo pcpu,pid,ppid,user,stat,args --sort=-pcpu|grep -v $$|head -6|sed 's/$//'
echo -e "$D$D"
````

### Check for Memory &SWAP Utilization
```` shell
Bold="\x1b[1m"
Blink="\x1b[5m"
F_Cyan="\x1b[36m"
END='\033[0m'
RED=$'\e[31m'
D="============================================"
#------Check for Memory &SWAP Utilization-----#
echo -e "$D$D"
echo -e "${Bold}${Blink}${F_Cyan}Checking MEMORY Details${END}"
echo -e "Total Memory Memory in MiB : "$(grep -w MemTotal /proc/meminfo|awk '{print $2/1024}')", in GiB : "\
$(grep -w MemTotal /proc/meminfo|awk '{print $2/1024/1024}')
echo -e " Memory Free Memory in MiB : "$(grep -w MemFree /proc/meminfo|awk '{print $2/1024}')", in GiB : "\
$(grep -w MemFree /proc/meminfo|awk '{print $2/1024/1024}')

echo -e "${Bold}${Blink}${F_Cyan}Checking SWAP Details${END}"
echo -e "Total Swap Memory in MiB : "$(grep -w SwapTotal /proc/meminfo|awk '{print $2/1024}')", in GiB : "\
$(grep -w SwapTotal /proc/meminfo|awk '{print $2/1024/1024}')
echo -e " Swap Free Memory in MiB : "$(grep -w SwapFree /proc/meminfo|awk '{print $2/1024}')", in GiB : "\
$(grep -w SwapFree /proc/meminfo|awk '{print $2/1024/1024}')
echo -e "$D$D"
````

### Checking For Process Utilization
```` shell
Bold="\x1b[1m"
Blink="\x1b[5m"
F_Cyan="\x1b[36m"
END='\033[0m'
RED=$'\e[31m'
D="================================================"
#------Checking For Process Utilization-----#
echo -e "$D$D"
echo -e "${Bold}${Blink}${F_Cyan}Current Process Utilization Summary :${END}"
echo -e "$D$D"
mpstat|tail -2
echo -e "$D$D"
````

### Print most recent 5 Reboot events if available
````shell
Bold="\x1b[1m"
Blink="\x1b[5m"
F_Cyan="\x1b[36m"
END='\033[0m'
D="============================================"
#------Print most recent 5 Reboot events if available-----#
echo -e "$D$D"
echo -e "${Bold}${Blink}${F_Cyan}Most Recent 5 Reboot Events${END}"
echo -e "$D$D"
last -x 2> /dev/null|grep reboot 1> /dev/null && /usr/bin/last -x 2> /dev/null|grep reboot|head -5 || \
echo -e "No system reboot events are recorded."
echo -e "$D$D"
````
### Print most recent 5 shutdown events if available
````shell
Bold="\x1b[1m"
Blink="\x1b[5m"
F_Cyan="\x1b[36m"
END='\033[0m'
D="============================================"
#------Print most recent 5 shutdown events if available-----#
echo -e "$D$D"
echo -e "${Bold}${Blink}${F_Cyan}Most Recent 5 Shutdown Events${END}"
echo -e "$D$D"
last -x 2> /dev/null|grep shutdown 1> /dev/null && /usr/bin/last -x 2> /dev/null|grep shutdown|head -5 || \
echo -e "No shutdown events are recorded."
echo -e "$D$D"
````
### System Login details
````shell
Bold="\x1b[1m"
Blink="\x1b[5m"
F_Cyan="\x1b[36m"
END='\033[0m'
RED=$'\e[31m'
D="============================================"
#------System Login details-----#
echo -e "$D$D"
echo -e "${Bold}${Blink}${F_Cyan}Current login users in system :${END}"
echo -e "$D$D"
who -q
who -H -a -l
echo -e "$D$D"
````
### Checking For Zombie Processes
````shell
Bold="\x1b[1m"
Blink="\x1b[5m"
F_Cyan="\x1b[36m"
END='\033[0m'
RED=$'\e[31m'
D="============================================"
#------Checking For Zombie Processes-----#
echo -e "$D$D"
echo -e "${Bold}${Blink}${F_Cyan}Do we have any Zombie Process on host?${END}"
echo -e "$D$D"
ps -eo stat|grep -w Z 1>&2 > /dev/null
if [ $? == 0 ]; then
  echo -e "Number of zombie process on the system are :" $(ps -eo stat|grep -w Z|wc -l)
  echo -e "\n  Below are the details of Zombie process on host\n"
  ZPROC=$(ps -eo stat,pid|grep -w Z|awk '{print $2}')
  for i in $(echo "$ZPROC"); do
      ps -o pid,ppid,user,stat,args -p $i
  done
else
 echo -e "Good News!!No zombie processes found on the system."
fi
````
