When the program is not running, the information about active customers and guitars is stored in 2 text files (one for each). The information of banned customers is always stored in a binary file, whether the program is being executed or not.

## Guitars:
The guitar information in the file is represented as follows: 

          1      10      100      0      Lucille
          2      10      60       2      Bill

Where, looking at the first line, “1” is the guitar ID, “10” is the daily price of the rental, “1000” is the value of the guitar, “0” is the state of the guitar (0 - available, 1 - rented, 2 - damaged) and “Lucille” it's the name. 

## Active Clients + Rentals:
This information is organized in a text file as shown below: 

          1      2      Mary
          5      1      10 4 2021      11 4 2021
          2      1      10 4 2021      15 4 2021

          2      3      John
          3      0      10 4 2021
          8      0      10 4 2021
          2      2      15 4 2021      20 4 2021

Where, the first line is the customer's information: “1” is the client ID, “2” is the total number of rentals made (completed or not) and “Mary” is the name. Knowing the number of rentals, in this case 2, and knowing that next we have the information related to those same rentals, then we have 2 rentals; the ID of the first rented guitar being “5”, “0” the state of the rental, "10 4 2021" the start date of the rental and "11 4 2021" the day of the delivery of the rented guitar. After the 2 rentals of the first costumer, we have the next customer, "John" with 3 rentals.


## Banned Customers
Since this information is kept in a binary file, it is not readable in the same way as the previous files, but its information is saved and displayed in the following format: name of the banned customer, ID and reason for being blacklisted (damaged guitars or late delivery).
