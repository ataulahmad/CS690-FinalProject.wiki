This document is to show how to run and use a running application.

## Run the application

* You can follow the steps in the [deployment documentation](https://github.com/ataulahmad/CS690-FinalProject/wiki/Deployment-Documentation) to run it in your local.

* There are two modes of running the application.
  * The normal usage without any additional parameter at program start.
  * The notify mode: Here you need to enter the start parameter `notify` to start in notification mode. An external scheduler can run periodically and can use this mode to check for due books and notify the customer. This mode has no UI.

## Usage

* After entering your login credentials, you will face a menu to select whether you want to Add Book, Show Book, or Quit

   * ![image](https://github.com/user-attachments/assets/ed5d99b3-9dc4-49ae-9adf-2642043d078e)

### Add Book

* For Adding Book you will be asked to enter title, genre, isbn, and a description. Then you are asked to select whether you want to add another book or not: 

   * ![image](https://github.com/user-attachments/assets/511825bf-24e3-4a81-b0fb-147544174e8c)


### Show Book

* To see the details of a book you have to enter the title as input. If there is a match then you will get the details on screen, otherwise it will say `No Book found!`:

  * ![image](https://github.com/user-attachments/assets/1b5f6f8d-d998-4065-8676-cc23768d8f31)

  #### Checkout
    * If the customer doesn't exist in the system then it will be added by entering the customer details.
      
    * ![image](https://github.com/user-attachments/assets/4f4b5771-55b3-4e88-8a16-2f0726feb3c6)

  #### Return Book
    
    * ![image](https://github.com/user-attachments/assets/ed360380-5470-46eb-82de-910453a69c22)


### Quit

* The program closes when the option Quit is selected.