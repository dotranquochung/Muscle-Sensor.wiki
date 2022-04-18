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
# Coding phase:
## Idea:
- EMG Detector will measure the electrical signal inside the muscle of the human body. Therefore, it will output the corresponding analog signal.
- To use EMG Detector to control other sensors, we need to implement ADC in atmega328.
## Background knowledge about AVR ADC:
- AVR ADC must be clocked at a frequency between 50 and 200kHz. Therefore, we need to prescaller bits for system clock to fit in the required range.
- 128 scaling factors is used by setting ADPS0, ADPS1, and ADPS2 bits in the ADCSRA register.
## Methods used:
- Initialization of ADC
- ADC conversion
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

