Welcome to the switchtool wiki!

>Usage: relay_k[num] [-para index] [total time] [high time]

  [num] 1,2,3,4.k1 and k2 use to USB,k3 k4 used to switch power by default
        if you want to change k1 and k2 to switch, connect P5,P6,P7 jumpper 
        to P5,P6,P7 character side
  [-para] Support two paramter 
        -s k3 k4 two channels switch by same time
        -m specific multi pulses,max number 10
        -d two channels work on different frequence
        index number of the specific pulse
  [total time] Time of the period,10ms
  [high time] Time of the pulse,10ms

Others:
  - CTRL + C: stop 
  - BackSpace: delete input

Examples:
 1. Switch USB,period 1000ms,active time 500ms,another word duty cycles 0.5:
      relay_k1 100 50
 2. Switch k3,period 1000ms,active time 300ms,duty cycles 0.3:
      relay_k3 100 30
 3. At the same time switch k3 k4,period 1000ms,active time 500ms,duty cycles 0.5:
      relay_k3 -s 100 50
 4. Specific multi pulses,"_-__--___---":
      relay_k3 -m 3 100 50 200 100 300 150
 5. Two channles work at same time
      relay_k3 -d 2000 100 k3 5000 100