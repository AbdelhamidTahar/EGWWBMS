# EGWWBMS

A C++ console-based management and billing application for handling clients, utility consumption (electricity, gas, and related billing flows), tiered consumption tranches, taxes, stamp fees, and local file-backed persistence.

## Overview & Key Modules

* **Client Management:** Add new clients (`AddNewClientProgram`), view all clients (`ShowAllClientsProgram`), and search by client ID or full name (`SerchForClientWithIDProgram`, `SerchForClientWithFullNameProgram`) backed by `ClientData`.
* **Billing & Consumption Flows:** Handle electricity, gas, and combined/global billing workflows (`ElectricityAndGasBill`, `ElectricityProgram`, `GasProgram`, `ElectricityOrGasBilProgram`, `GlobalElectricityOrGas`), including listing and searching bills (`ShowAllElectricity&GasBillsProgram`, `SerchForElectricityAndGasBillWithIDProgram`, `SerchForElectricityAndGasBillWithClientID`) backed by `ElectricityAndGasBills`.
* **Tranches, Taxes & Fees:** Model and calculate consumption tiers (`Tranche`, `TranchesData`, `TranchesDataProgram`), tax rules (`Taxes`, `TaxesProgram`), and stamp duties (`StampProgram`).
* **Menus, UI & Utilities:** Navigation menus (`MainMenuProgram`, `AddMenuProgram`, `SarchMenuProgram`) alongside input handling (`Input`), console formatting/printing (`Print`, `UI`), and math helpers (`Math.h` / `MAth.cpp`).
* **File Persistence:** Reads and writes application data using local data files and `*DataFile*` classes inside the `EGWWBMS/` directory.

## Repository Structure

```text
EGWWBMS/
├── EGWWBMS.slnx         # Visual Studio solution file
├── .gitignore           # Ignored build artifacts and cache files
├── README.md            # Project documentation
└── EGWWBMS/
    ├── EGWWBMS.cpp      # Application entry point
    ├── Client*          # Client models, file I/O, and client screens
    ├── Tranche*         # Tiered consumption logic and data files
    ├── Taxes* / StampProgram* # Tax and fee calculations
    ├── *Bill* / Electricity* / Gas* / Global* # Billing logic and data persistence
    ├── *MenuProgram* / UI* / Input* / Print* / Math* # Menus, UI, I/O, and helpers
    └── ClientData, ElectricityAndGasBills, ... # Local data files
```

## Building and Running

### Visual Studio (Windows)
1. Open `EGWWBMS.slnx` in Microsoft Visual Studio.
2. Select your build configuration (e.g., `x64` `Debug` or `Release`).
3. Build the solution (`Ctrl + Shift + B`) and run `EGWWBMS`.

### Command Line (`g++`)
```bash
g++ -std=c++17 -IEGWWBMS EGWWBMS/*.cpp -o EGWWBMS
./EGWWBMS
```

## Repository & Codebase Notes
* A few files currently carry minor typos or duplicated naming suffixes (such as `SarchMenuProgram*`, `SerchForClient*`, `ElectricityAndGasBillDataFilecpp.cpp`, `TranchesDatacpp.cpp`, and `MAth.cpp`); consider normalizing those filenames and `#include` directives in a future cleanup commit.
* Documenting the exact record format inside local data files (`ClientData`, `ElectricityAndGasBills`, and tranche/tax files) as well as the tariff calculation rules will make the codebase easier for others to inspect and maintain.