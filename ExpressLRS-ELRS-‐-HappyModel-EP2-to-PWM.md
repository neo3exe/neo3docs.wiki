This is to use EP2 receivers to accept PWM instead of CRSF on the tx rx pins

Connect to the receiver via WiFi, in the browser address bar (usually 10.0.0.1 or its IP if it is connected to home wifi) add /hardware.html to configure the pins

clear out the values in the CRSF tx rx pin (empty text box)
![image](https://github.com/neo3exe/neo3docs/assets/631416/f9da28f6-9b2e-435d-9ad8-0203a7772bd8)

further down the page, set the output pin to 3,1 (refers to the pins used by the tx & rx) note the order of the number here
![image](https://github.com/neo3exe/neo3docs/assets/631416/4d471b55-3459-4f64-add9-8b4d2256b669)

At the bottom of the page, hit 'Save Target Configuration' and reboot

Connect to it again via WiFi, and this time go to the 'Model' Tab

With this particular receiver, I have ch1 as throttle and ch2 as steering, hence the failsafe values of 988us (low) 1500us (middle) for steering
The mode is set to 333hz as that is what my servo can communicate at, check the specs of your servo and esc.
![image](https://github.com/neo3exe/neo3docs/assets/631416/c3ca7df1-f43c-4b19-adfb-621d9b0e23f7)
