Welcome to the DataRepProjectHealthTracker wiki!

This React App allows you to create,read, update and delete health entry items. 
These each contain the following information: 
1: Number of steps walked in the date
2: Distance walked
3: Current Weight
4: Calories Consumed
5: Calories Burned
6: Date of Entry

![image](https://github.com/user-attachments/assets/708b6612-7173-4ee8-adfc-f689e2eaffae)

Creating a Health Entry

![image](https://github.com/user-attachments/assets/ca467258-815f-4604-a47c-7ff0d7bc5159)
As you can see, you can easily create entries by entering in the details and simply clicking the button.
The application uses a backend server API to communicate with thee clients requests for data. All entries are stored in a Mongo Database.

You can Read health entries on the see health data page:

![image](https://github.com/user-attachments/assets/5425a57a-12a6-4215-b8cc-80b9712a4775)

The app also lets you update entries by clicking on the update button which brings you to a page wheere you can enter in the new details.

![image](https://github.com/user-attachments/assets/a4ee4d51-db7e-45e7-8871-183f009502f9)

You can also search for specific entries with their ID using the search in the read health entries page. When the id is submitted, it redirect the user to a page with the specific entry details 

![image](https://github.com/user-attachments/assets/3da37d9e-f415-4cbd-af35-7d9709589443)

![image](https://github.com/user-attachments/assets/59473239-2284-4457-95ed-8ea54975f917)

The app also has a set of graphs that accurately display the steps and weight tracked over time using d3.js

![image](https://github.com/user-attachments/assets/fc9a3892-1faf-4ef5-81eb-09015b067260)

![image](https://github.com/user-attachments/assets/46f4b310-9c90-43b8-b08d-cc8a541090d8)






