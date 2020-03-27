# Implemented RPN Functions

## Stack control
* **ENTER**: Evaluates equation in the command line. If a number, pushes to stack. If the command line is empty, pushes the stack by duplicating X register.
* **SWAP** (arrow key down): Swaps X and Y registers. The command line is unchanged. Alternatively use _swap_ in command line.
* **ESC**: clears command line and messages.
* **Previous command** (arrow key up): Restores the previous command in the command line.

## Math
* **+** : Adds registers X and Y, puts into X, pops stack. Previous X stored.
* **-** : Subtracts Y-X, puts into X, pops stack. Previous X stored.
* **\*** : Adds registers X and Y, puts into X, pops stack. Previous X stored.
* **/** : Divides Y/X, puts into X, pops stack. Previous X stored. If division by zero, stack is unchanged, error displayed.
* **^** : Computes Y power X, puts into X, pops stack. Previous Y stored. 0^0=1. Zero power negative integer is handled as a division by zero.
* **pow** : The same as above
* **neg** : Changes sign of X. Previous X stored.

## Trigonometry
* **amode** : sets the angle computation mode. 0-degrees, 1-radian, 2-gradian. An alternative use is _amode(deg)_, _amode(rad)_ or _amode(grad)_ in the command line
* **sin** : Computes sine of X register. Accuracy warning is given if |X| > 1e18 radian.
* **cos** : Computes sine of X register. Accuracy warning is given if |X| > 1e18 radian.
* **tan** : Computes sine of X register. Accuracy warning is given if |X| > 1e18 radian.
