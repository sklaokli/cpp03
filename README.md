# cpp03

42 Bangkok C++98 Module 03 — single, multiple, and virtual inheritance (resolving the diamond problem).

## Exercises

| Exercise | Binary | Focus |
| :--- | :--- | :--- |
| `ex00/` | `a.out` | Base `ClapTrap` class |
| `ex01/` | `a.out` | Single inheritance (`ScavTrap` -> `ClapTrap`) |
| `ex02/` | `a.out` | Sibling derived class (`FragTrap` -> `ClapTrap`) |
| `ex03/` | `a.out` | Virtual inheritance (`DiamondTrap` -> `ScavTrap`, `FragTrap`) |

## Build

```bash
cd ex03 && make && ./a.out
```
