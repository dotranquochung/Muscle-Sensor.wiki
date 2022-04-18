# Welcome to the journey!

# Researching phase:
- How each sensor works?
- The interaction between sensors and motor.
- Pin diagram of the Arduino Uno Rev 3

Sensor purchases:
- Name: Grove EMG Detector
- Price: $32.90
- Link to view: https://www.digikey.com/catalog/en/partgroup/grove-emg-detector/59501

## EMG Detector
- EMG Detector has 3 pins: VCC, GND, Analog Output
- EMG Detector will measure the electrical signals of the neuron paths along the human's body. 
- To achieve this purpose, EMG Detector will use three electrodes, included in the package, to detect the signals in 
muscle fibers.
- Then, the sensor will output the rectified wave based on the strength of the measure signal of the muscle fiber

## Servo Motor
- Based on the output of the EMG Detector, the Servo Motor will rotate or stay the same
- The rotation of the Servo Motor is in the range of 0 - 180 degree

Comments:
- This is a basic if we used Arduino IDE to code the project. However, the challenge part is to compile with avr/io with C code
--------------------------------------------------------------------------------------------------------------------------------
# Coding phase
## Idea
- EMG Detector will measure the electrical signal inside the muscle of the human body. Therefore, it will output the corresponding analog signal.
- To use EMG Detector to control other sensors, we need to implement ADC in atmega328.
## Background knowledge about AVR ADC
- AVR ADC must be clocked at a frequency between 50 and 200kHz. Therefore, we need to prescaller bits for system clock to fit in the required range.
- 128 scaling factors is used by setting ADPS0, ADPS1, and ADPS2 bits in the ADCSRA register.
## Methods used
- Initialization of ADC
- ADC conversion:
 + -> ADC channel in the ADMUX register.
 + -> This function reads ADC value from the selected channel and returns a 16-bit value.
--------------------------------------------------------------------------------------------------------------------------------
# Demo phase:
## 1. Testing with Arduino IDE 
### **Phase 1: Test the EMG Detector - Datasheet**
- After receive the package, I tested the sensor right away. 
- Electrodes placement: Placing three electrodes like in the datasheet
#### **Result** 
Received unexpected result due to multiple muscle activating.
Analog output ranges from 230 - 370

### **Phase 2: Test the EMG Detector - Myoware Datashet**
- With the electrodes placement in the MyoWare Muscle Sensor datasheet, I got better results.
#### **Result**
Control the analog output of the signals
Analog output ranges from 250 - 320

### **Phase 3: EMG Detector and Servo Motor**
- Since the output is measured by ms, the Servo Motor kept moving. Therefore, I have to adjust the time delay for the EMG detector
- By delaying the output of EMG, I have to wait for 1 second after contract the muscle to see the actual output on the Servo.
#### **Result**
Desired output: the sensors worked together as expected.
When the EMG outputs > 300, the Servo Motor will rotate 170 degree.

## 2. Testing with AVR Code
### **Phase 1: Test the EMG Detector and Servo Motor**
- The Servo Motor is not rotating, it seemed like it is not reading the analog output from the EMG Detector correctly.
- After various trails, it rotated a little bit but not as desired.
- Therefore, I replace the Servo Motor with LED to easier to implement.

### **Phase 2: Test the EMG Detector and LED**
- LED light up when muscle is contracted but the response time is not desired.
- It is because it takes 1-3 seconds for the muscle to fully relax.
- Video demo: https://youtube.com/shorts/G9AUJioNAu4?feature=share
--------------------------------------------------------------------------------------------------------------------------------
# Conclusion and Thoughts
## Conclusion
- As shown in the demo, the response of the LED/Servo Motor is not as desired: the analog read from the EMG Sensor fluctuating a lot - it is because the muscle is hard to control.
- Why the muscle hard to control? It is because after we contracted the bicep, it is not totally rest, we can feel it is pumped by blood. After resting for 1-2 minutes, the data is more stable - this is shown in this recorded plot.
![demo](https://user-images.githubusercontent.com/49627097/163747404-25c6d689-0f4b-4f6d-ab54-c50bc8146ea3.png)
## Thoughts
- Compared to well-prepared code in the lab, it is really hard and required much more research/understanding.
- With the Arduino IDE, I can easily implement the project with a few lines of code and get desired result. However, using AVR is much more challenging. Therefore, I changed Servo Motor to LED.

# Resources
- ADC AVR: https://embedds.com/adc-on-atmega328-part-1/
- ADC Tutorial: https://www.xanthium.in/atmega328p-10bit-sar-adc-usart-serial-transmit-to-pc-data-acquisition-tutorial
- ADC reads: https://maker.pro/custom/tutorial/how-to-take-analog-readings-with-an-avr-microcontroller