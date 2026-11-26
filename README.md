# SuperMarket Pro

A supermarket management program in C++17, run from the console. I wrote it to practice OOP in C++ on something with real moving parts: users, stock, a cart and invoices.

## Features

- Three roles. Admin does everything. Cashier can sell and view reports. Buyer has no management rights.
- Inventory: add, edit, delete, search by name, low-stock report
- Point of sale: cart, stock check before checkout (all or nothing), printed invoice with discounts and total
- Sales history with revenue
- Data is saved to plain text files in `./data` after every change. Bad lines are skipped on load.

## Structure

```
src/       main.cpp, Application.cpp (menus), SupermarketService.cpp (storage)
include/   Product, User (abstract, with Admin / Cashier / Buyer), Invoice, service and helpers
```

The UI layer never touches the files. Only `SupermarketService` does. Products validate their own setters, so negative prices or stock are rejected. Users are held in `std::shared_ptr`.

## Build

You need a C++17 compiler (it uses `std::filesystem`).

```bash
g++ -std=c++17 -O2 -Iinclude src/main.cpp src/Application.cpp src/SupermarketService.cpp -o build/SuperMarketPro.exe
```

CMake works too: `cmake -B build && cmake --build build`.

## First run

Two demo accounts are created: `admin` / `admin123` and `cashier` / `cash123`. Change them if you use this for anything real. More users can be added from Admin, Manage users.

Mahmoud Saleh
