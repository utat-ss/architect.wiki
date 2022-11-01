Architect is designed to support easy extension of the core systems library. This page will explain how. Follow the environment setup instructions in the [README](../blob/main/README.md) before starting.

The general workflow for introducing extensions is roughly:
1. Create a new branch off `main`
1. Make your changes
1. Create a pull request
1. Profit! 💸

# Add new LUT files
To add a new LUT file, create a new `.csv` file in the [LUTs](architect/luts) directory. If the quantities represented by the LUT have units, write these units as the header row of the file. For example, the quantum efficiency LUT for a camera sensor might look something like this:

| nm   | %  |
|------|----|
| 800  | 0  |
| 1000 | 82 |
| 1200 | 84 |
| 1400 | 82 |

# Add new components

# Create a tradebook
To create a new tradebook, follow these steps:
1. 
1. Navigate to `tradebooks`
1. Create a new `.ipynb` file. You may also duplicate the `template.ipynb` file to start with a template

# Accessing 

## Example tradebook 