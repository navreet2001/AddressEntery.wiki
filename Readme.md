Extend your previous exercise application AddressBookApplication. so that contains an instance of a class AddressBook. The AddressBook class holds a collection of objects of the class AddressEntry. An AddressEntry represent a single contact in your AddressBook. Look at the requirements of Project 1 to consider what kind of data structure you might used for your collection of AddressEntry objects so that you efficiently - load from file, list in alphabetic order, search/find, add and remove.

 

Note: this work can help you with your Project 1 requirements.

 

In the main method of AddressBookApplication you are to create an instance of AddressBook (call it ab).
NEXT, you are to create a method in your AddressBookApplication called void initAddressBookExercise(ab) that creates 2 instances of AddressEntry and places them in ab (an AddressBook) collection called AddressEntryList. NEXT, the initAddressBookExercise method it calls the AddressBook's ab.list() method.
NOTE: The AddressBook's list() method cycles through the collection of AddresEntry objects using an iterator the contained in AddressBook and print outs the information to the console window calling toString() methods on each of its AddressEntry objects.
Note: AddressEntry class must have a String toString() method that takes all of its data elements and composes a nicely formated string from its values and returns this string. Again refer to Project 1.
Basically you will be implementing these Parts of the UML classes from Project 1
the packages you will use and their classes are:

address = contains AddressBookApplciation class
address.data = contains AddressEntry and any other data classes you created.

