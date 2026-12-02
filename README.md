# Courier Parcel Booking & Charge Estimator

A simple menu-driven console application built in C++ to manage parcel bookings, calculate shipping charges based on service type, generate unique tracking IDs, and store/search records using file handling.

## Features

- **Parcel Booking:** Captures customer name, parcel weight, dimensions (length, width, height), service type, distance, and speed class.
- **Function Overloading for Charge Calculation:**
  - **Local:** `calculateCharge(weight)` — calculated based on weight only.
  - **Domestic:** `calculateCharge(weight, distance)` — calculated based on weight and distance.
  - **Express:** `calculateCharge(weight, distance, speedClass)` — calculated based on weight, distance, and delivery speed (Standard, Priority, Same-Day).
- **Auto-Generated Tracking ID:** Generates sequential tracking IDs (`CR1001`, `CR1002`, etc.) based on existing records.
- **Persistent Storage:** Appends all booking records to `bookings.txt` using pipe-delimited (`|`) formatting.
- **Search & Receipt Generation:** Reads `bookings.txt` to search bookings by Tracking ID and prints a formatted receipt.

## Concepts Used

- **Classes & Objects** (`Courier` class)
- **Structures** (`Parcel` struct inside `Courier`)
- **Constructors** (Default constructor initializing `bookings.txt`)
- **Function Overloading** (`calculateCharge()` with 1, 2, and 3 parameters)
- **File Handling** (`ifstream` and `ofstream` in append mode)
- **Standard Libraries:** `<iostream>`, `<fstream>`, `<string>`

## Project Structure

```text
├── main.cpp        # Complete C++ source code
├── bookings.txt    # Auto-generated file storing parcel records
└── README.md       # Project documentation

## How to Run

1. **Compile the code:**
   ```bash
   g++ main.cpp -o courier
   ```

2. **Run the executable:**
   ```bash
   ./courier
   ```
   *(On Windows, run `courier.exe`)*

## Sample Output

### Booking & Receipt
```text
============================================
          COURIER MANAGEMENT SYSTEM
============================================
1. Book New Parcel
2. Search Booking by Tracking ID
3. Exit
============================================
Enter your choice: 1

========== NEW PARCEL BOOKING ==========
Customer Name: Devendra Kumawat
Enter Weight (kg): 5
Enter Length (cm): 20
Enter Width (cm): 15
Enter Height (cm): 10

Select Service Type:
1. Local
2. Domestic
3. Express
Enter choice (1-3): 3
Enter Distance (km): 120

Select Speed Class:
1. Standard Express
2. Priority Express
3. Same-Day Express
Enter choice (1-3): 2

Booking saved successfully!

============================================
           COURIER BOOKING RECEIPT
============================================
Tracking ID   : CR1001
Customer Name : Devendra Kumawat
Weight        : 5 kg
Dimensions    : 20 x 15 x 10 cm
Service Type  : Express
Distance      : 120 km
Speed Class   : Priority Express
--------------------------------------------
Total Charge  : Rs. 445
============================================
           Thank You For Booking!
============================================
```

### Search Output
```text
Enter your choice: 2

Enter Tracking ID: CR1001

Booking Found Successfully!

============================================
           COURIER BOOKING RECEIPT
============================================
Tracking ID   : CR1001
Customer Name : Devendra Kumawat
Weight        : 5 kg
Dimensions    : 20 x 15 x 10 cm
Service Type  : Express
Distance      : 120 km
Speed Class   : Priority Express
--------------------------------------------
Total Charge  : Rs. 445
============================================
           Thank You For Booking!
============================================
```

### Stored Record (`bookings.txt`)
```text
CR1001|Devendra Kumawat|5|20|15|10|3|120|2|445
```
