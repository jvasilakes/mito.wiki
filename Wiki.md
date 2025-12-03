This wiki will describe various aspects of the project in detail.


# Load Cell

The load cell is a simple stainless steel bracket with four 350 Ohm strain gauges in a Wheatstone bridge configuration, as shown below.

![Mito](https://github.com/jvasilakes/mito/blob/master/pics/load_cell_diagram.png?raw=true)

The figure on the right shows the orientation of the strain gauges on the steel bracket. This orientation, mirrored on either side of the steel bracket, ensures maximum sensitivity to axial tension while minimizing sensitivity to bending. 

The wiring diagram is shown in the left figure. This shows how each strain gauge resistor is connected to the others and how the Wheatstone bridge is wired to the ADC circuit via the E+ (red), E- (black), A+ (white), and A- (green) terminals on the Mito PCB.

