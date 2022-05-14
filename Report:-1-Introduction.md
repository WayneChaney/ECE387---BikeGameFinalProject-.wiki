**Introduction**

This page is the introduction to the ECE 387 Bike Game Group Project Report. 

The project's intentions was to create an interactive bike controller to be used to play games on a supplementary laptop. In order to accomplish this, the team decided to emulate keyboard and mouse inputs onto the laptop using pushbutton that were to be mounted on the handlebars. The team also wanted the bike portion of the project to have an impact on the controller. In order to do this, the team wanted to implement a threshold rpm that the bike would have to be pedaling in order for any input to be sent to the laptop. This was done by recording the amount of chains from the bike chain pass a wheel encoder. This value divided by a set threshold time gave us the rpm which can be compared to a static value in order to determine the state of the inputs. 

The following pages describe certain aspects of the project and go further in depth into the technical aspects of the physical design and code.

**Page 2: Components**

Describes the materials used for the project

**Page 3: Physical Design**

Describes the physical layout of the project. This is where the demo videos and overall design image is located.

**Page 4: Code Design**

Describes the code used for the project

**Page 5: Interrupt and Encoder Information**

Describes the Interrupt and Wheel Encoder portion of the code in more detail**