Source Code: https://umkc.box.com/s/krfazbaxrjs08uqvh8gclejxgpauku22

Instructions to execute Source Code: LibraryManagementSystem

Step 1: Start the Mongo Server(Refer Installation PPT)

Step 2:Install node modules (command: 'npm install')

Step 3: Start node server (command: 'npm run start')

Step 4: Navigate to localhost (http://localhost:3000/) to display and interact with the application

In Class Programming (ICP):In the above use case, implement update and delete functionality (user should able to update the book details and delete the book from the database)

Implementation: To finish the back-end, two additional functions, update book(allow users to edit the book information) and delete book(allow users to delete the book information from the list), were added into router book.js.


<a href="https://ibb.co/52kqcfS"><img src="https://i.ibb.co/KmDCy3f/Screenshot-501.png" alt="Screenshot-501" border="0"></a>

The main page displays the list of the books that are stored in the database by using getBook() function. It is also linked to book-create page.
 
<a href="https://ibb.co/y6Dt6d4"><img src="https://i.ibb.co/6H2zHrX/Screenshot-502.png" alt="Screenshot-502" border="0"></a>

All the users' inputs are stored in bookForm. form() getter is used to manipulate the data between inputs and bookForm. onSubmit() function is used to check the validation of the datas and upload the information into the gallery if they are valid. onReset() is used to reset all the information if users want to redo everything.

<a href="https://ibb.co/ZTYrTyW"><img src="https://i.ibb.co/3hMbhtB/Screenshot-503.png" alt="Screenshot-503" border="0"></a>

<a href="https://ibb.co/hB26d9z"><img src="https://i.ibb.co/N9WvNCB/Screenshot-504.png" alt="Screenshot-504" border="0"></a>

In book-detail page, getbookDetails() function is used to display the book information. deleteBook() function is used to delete all the book information from the database.

<a href="https://ibb.co/XyYSRyw"><img src="https://i.ibb.co/Jx35Jxh/Screenshot-505.png" alt="Screenshot-505" border="0"></a>

Most of the book-edit structure is identical to the book-create but deleteBook() function is needed to delete old books' information and replace the new one in the database.

<a href="https://ibb.co/GvwQTGF"><img src="https://i.ibb.co/8D3gcGX/Screenshot-506.png" alt="Screenshot-506" border="0"></a>

<a href="https://ibb.co/g7J38tx"><img src="https://i.ibb.co/rtHmh5V/Screenshot-507.png" alt="Screenshot-507" border="0"></a>

Output:

<a href="https://ibb.co/CW1gD3C"><img src="https://i.ibb.co/7bYPLdM/Screenshot-508.png" alt="Screenshot-508" border="0"></a>

<a href="https://ibb.co/Zhp7Mx4"><img src="https://i.ibb.co/sFdzVqx/Screenshot-509.png" alt="Screenshot-509" border="0"></a>

<a href="https://ibb.co/C5SCbCs"><img src="https://i.ibb.co/SXZYtY7/Screenshot-510.png" alt="Screenshot-510" border="0"></a>

<a href="https://ibb.co/HDSGTdx"><img src="https://i.ibb.co/ccB2hLC/Screenshot-511.png" alt="Screenshot-511" border="0"></a>

