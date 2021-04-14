## Guitar Structure:

      typedef struct guitar{
          int ID;
          char nameGuitar[SIZE];
          int dailyPrice;
          int value;
          int stateGuitar;
      }guitars, *pgui;

This structure consists of the main characteristics of the guitars: the identification number (ID), the name of the guitar, the rental price per day, the value of the guitar and its status (0 - available, 1 - rented, 2 - damaged).
The guitar information is stored in a dynamic structure vector, as shown in the following example: 

                Guitar1  |  Guitar2  |  Guitar3  |  GuitarN

## Rentals Structure:

      typedef struct rental{
          int IDGuitar;
          int rentalState;
          struct date initialDate;
          struct date deliveryDate;
          struct rental *next;
      }rentals, *prent;

This structure consists of the main characteristics of the rentals: ID o the guitar, the state of the rental (0 - in progress, 1 - delivered, 2 - delivered damaged), the start date of the rental of a guitar and the date of its delivery. These dates have an auxiliary structure where the day, month and year are stored. The rental structure will be used for the secondary list (one node per rental), referred below. 

## Clients Structure:

      typedef struct client{
          char nameClient[SIZE];
          int numbRentals;
          int ID;
          struct client *next; 
          prent start; 
      }clients, *pcli;


The clients structure contains all the relevant information for each customer: name, number of guitars rented and ID, plus a pointer to the beginning of the rental structure, which will serve to record all the rentals that a given customer has made. It is used for the main list (one node per customer), as mentioned below.

The representation of clients is done through a linked list (list of lists), as represented in the example below: 

![c_linkedlist](https://user-images.githubusercontent.com/45792504/114742149-bb92cc00-9d4b-11eb-8aa2-cbfb5c6850bc.PNG)