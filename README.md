# INET3101 Module 4 Assignment 4

Airline Seat Reservation System

# Problem Statement

Colossus Airlines has one airplane with 24 seats and runs two flights each day (outbound and inbound). The goal of this project is to create a C program that lets users check seat availability, assign customers to seats, remove reservations, and view seat lists using a menu system. The program must also save reservation data to a file so the information is not lost when the program closes.

# Describe the Solution

I created a menu-based C program that stores seat data in an array of structures for both flights. Each seat keeps the seat number, whether it is assigned, and the customer’s name. The program loads data from a file at startup and saves changes after assignments or deletions so reservations stay stored.

# Pros and Cons of the Solution

### Pros
- Simple and easy to use menu
- Saves data so reservations are not lost
- Organized using structs and arrays

### Cons
- Fixed to only 24 seats
- Basic file storage with limited error handling
- Not designed for large or real airline systems
