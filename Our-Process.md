The design and construction of this project required us to learn about several different types of systems and implement each of them into one cohesive, final product.

### **Load Sensors**

### **PC Fan**
The PC fan used in our prototype required 12 volts to run, since the Arduino is only capable of producing 5V, an additional 9V battery had to be added to the system. After the power was resolved, the goal was to activate the fan only when the system was triggered by the correct dumbbell weight. This is where the PN2222 comes into play, it must essentially serve as a switch for the PC fan.

#### Quick Background on Transistors
* The transistor has three terminals, base, collector, and emitter. The collector is wired to ground, emitter to the negative lead of the fan and the gate is driven by the Arduino and/or battery. Since we are using the transistor as a switch, this mimics a grounded-emitter transistor circuit (similar to a light switch). As the base voltage rises, the emitter and collector currents rise exponentially. Collector voltage drops because of reduced resistance. If the voltage difference between the collector and emitter is near zero, the collector current is limited only by load resistance (the fan) and the battery supply voltage. This state is referred to as saturation, the current can flow from the collector to the emitter freely. In laymen's terms, the fan is on.

While testing the fan, we simply used a push button as an arbitrary trigger before we added it to the full system.

### **Servo Motor**
### **LCD Screen**
### **Bringing it all Together**