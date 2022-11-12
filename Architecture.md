Architect is composed of the following major components:
- Systems
- Tradebooks
- LUTs

Let's describe each in turn.

![Class Diagram](docs/classes.png)
![Package Diagram](docs/packages.png)

# Systems
Systems form the backbone of Architect; they are individual collections of mathematical models, represented as classes.

Mathematical models are described in UTAT's [Mathematical Modelling](https://www.notion.so/utat-ss/bff1d076c18a4f96a614a5854de1f4ca?v=a79ceef268124e65b7b47da359eefbcb) database.

Each System class is defined by a series of methods that describe the fundamental mathematical properties of that system. 

For example, the foreoptic is defined by its diameter, image diameter, image area, and f-number. These properties appear in the Foreoptic System class as the methods `get_diameter`, `get_image_diameter`, `get_image_area`, and `get_f_number`.

To add new Systems, see the instructions [here](https://github.com/spacesys-finch/architect/wiki/Extension#add-new-systems).

# Tradebooks
A tradebook is an interactive Python notebook used to conduct tradeoff analyses and visualizations. Tradebooks are the interface through which Architect's library of systems are connected together to run meaningful analyses.

# LUTs
Lookup tables (LUTS) are data structures used to represent data that is 2-dimensional. An example of a typical LUT is the quantum efficiency of a sensor. An example LUT for the quantum efficiency of the Tau Swir can be found [here](https://github.com/spacesys-finch/architect/blob/main/architect/luts/sensors/tauswir_quantum_efficiency.csv). You can read more about lookup tables [here](https://en.wikipedia.org/wiki/Lookup_table).

