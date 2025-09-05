# TarRuleSrc2

## Overview
TarRuleSrc2 is a C++ program designed to search for cellular automaton rules that meet specific requirements. It generates and evaluates rules based on user-defined constraints, simulating patterns over a grid and identifying rules that produce desired outcomes. The program is particularly useful for researchers and enthusiasts working with cellular automata that is lazy or has an outdated PC (for example, a laptop with Windows 7).

## Features
- **Custom Rule Parsing**: Supports parsing of rules in Hensel notation.
- **Pattern Evolution**: Simulates the evolution of patterns on a grid using specified rules.
- **Rule Space Calculation**: Dynamically calculates the rule space based on pattern evolution.
- **Pattern Comparison**: Compares patterns to identify matches based on user-defined constraints.
- **Random Rule Generation**: Generates random rules within specified bounds.
- **Result Logging**: Outputs results to a file for further analysis.

## How It Works
1. **Input Requirements**: The program reads constraints and initial patterns from a `requirements.txt` file.
2. **Pattern Simulation**: It simulates the evolution of patterns on a grid using randomly generated rules.
3. **Rule Matching**: The program checks if the evolved patterns match the target pattern within the specified constraints.
4. **Result Output**: Matching rules and their details are logged in `TarRuleSrc_result.txt`.

## File Requirements
- **requirements.txt**: This file must contain the following:
  - Rule constraints (`r:`), period constraints (`p:`), and Δx Δy movement constraints (`x:` and `y:`).
  - Initial (`==start`) and target (`==target`) patterns in RLE (Run Length Encoded) format.

### Example `requirements.txt`:
```
r: B3/S23 B3/S23
p: 1 10
x: -1 -1
y: -1 -1
==start
bo$2bo$3o!
==target
bo$2bo$3o!
==end
```

## Usage
1. **Compile the Program (optional if you're on Windows or Ubuntu)**:
   ```bash
   g++ -o TarRuleSrc2 TarRuleSrc2.cpp
   ```
2. **Run the Program**:
   ```bash
   ./TarRuleSrc2
   ```
3. **Output**:
   - Results are saved in `TarRuleSrc_result.txt`.
   - The console displays progress updates, including the number of rules tested and results found.

## Dependencies
- Standard C++ libraries (`<iostream>`, `<fstream>`, `<cstring>`, `<string>`, `<random>`, `<bitset>`), if you want to compile the program yourself.
- Otherwise, executable file for Windows and Ubuntu is provided.

## Key Structures and Functions
- **`Rule`**: Represents a cellular automaton rule with birth (`B`) and survival (`S`) conditions.
- **`parseRLE`**: Parses RLE-encoded patterns into a grid.
- **`evolve`**: Simulates the evolution of a pattern on the grid.
- **`ComparePattern`**: Compares two patterns for equivalence.
- **`randomRule`**: Generates a random rule within specified bounds.
- **`calc_rulespace`**: Calculates the rule space for a given pattern and rule.

## Output
- **`TarRuleSrc_result.txt`**: Contains details of matching rules, including:
  - Displacement (`dx`, `dy`).
  - Period (`T`).
  - Size of rulespace (`space`).
  - Rule in Hensel notation.
  for specified target and
  - Type (`diag`, `orth`, or `obli`).
  - Speed/Period (`xc/t` for diagonal or orthogonal ones, `(x,y)c/t` for oblique ones, or `pt` for stable ones.)
  - Size of rulespace (`space`).
  - Rule in Hensel notation.
  for unspecified target.

## Limitations
- Supports only R1 Moore INT rules, expressed in Hensel notation. 
- Grid size is fixed at 64x64.
- Maximum of 5000 results can be logged.

- For 3/4-state or 4-state-emulated-R2INT rules, use [FWKnightship's Original one](https://conwaylife.com/forums/viewtopic.php?f=11&t=6458&p=207834#p207834).
- For 2-state Non-INT rules/HROT/Generations, use [AforAmpere's EnumPattEvo](https://github.com/AforAmpere/EnumPattEvo).

## Compared to others
### TarRuleSrc 1.5
 - Requires Golly and Python.
 - The output is hard to read.
 - Slower and less efficient.
 - Overwrites clipboard.
 - More strict constraints.
### TarRuleSrc 2.2
 - Don't require additional dependencies(Golly and Python).
 - More readable output.
 - Don't overwrite clipboard.
 - More user-friendly.
### EnumPattEvo
 - Requires Linux.
 - More efficient.
 - Supports more constraints and rules.
 - Scans the whole rulespace instead of taking random samples.

## Authors
- **islptng** and **EvinZL**, 2025  
- Special thanks to **FWKnightship** for inspirations to key functions (`parseRLE`, `ComparePattern`, and `GridPtr`).

## License
This project is open-source. Feel free to modify and use it for research or personal projects.

## Contact
For questions or contributions, please contact the author.
- It is preferred to make posts directly in the forum thread (https://conwaylife.com/forums/viewtopic.php?f=9&t=6892);
- Or contact the authors on Discord (islptng_08405 and potatoes3905(EvinZL)).
- Don't email, please.

# Rulegolfing tips using TarRuleSrc2
- Get compute-rule.py in Golly.
- Write a Python script that directly executes TarRuleSrc2 from the pattern in Golly.
## When to give up?
- When the rulespace is too small to search (for example, 2^20), give up after 16777216 tests.
- When the rulespace is not chaotic enough to find a good match, don't run test at all and restarting is better.
- When the rulespace is too explosive, don't run test at all and restarting is better.
- ["T-and-Tub"](https://conwaylife.com/forums/viewtopic.php?f=11&t=6956), as well as "T-logic 4" and ["Calthrops"](https://conwaylife.com/forums/viewtopic.php?f=11&t=6900), were created using this tool.
- This readme is generated by AI and fixed manually. It's not perfect, there must be some mistakes.
