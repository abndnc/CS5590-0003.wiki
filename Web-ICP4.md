1.Hover Image: 

Look at the Image I and Image II for reference. When the user mouse hovers on the image, it should change the background of the empty frame with relevant images and text. For example, when the mouse hovered on the first image in Image I, it should change the contents (both background-image and text) of the empty frame, as shown in Image II. 

Code Reference: https://codepen.io/saisrinarne/pen/RwbZdyy

Note: We have provided basic (HTML and CSS) code, you need to write JavaScript code

Implementation: For the upDate function, it changes the url for the background image and the text of the div with the id 'image' whenever the user hovers to any of the preview pictures. If else statement is used to identify which pictures the user is hovering. The unDo function basically just update the background image and the text back to original when the user no longer hovers any pictures. Lastly, jquery needs to get ready so that the javascript can be executed.

<a href="https://ibb.co/PG3J767"><img src="https://i.ibb.co/s9kc0V0/js1.png" alt="js1" border="0"></a>

<a href="https://ibb.co/4f6VpTw"><img src="https://i.ibb.co/th7JDsw/js2.png" alt="js2" border="0"></a>

<a href="https://ibb.co/8bQw7Rj"><img src="https://i.ibb.co/9hd0rfq/html.png" alt="html" border="0"></a>

<a href="https://ibb.co/kVLhZx5"><img src="https://i.ibb.co/7x3GhXj/output1.png" alt="output1" border="0"></a>

<a href="https://ibb.co/W2GPtNZ"><img src="https://i.ibb.co/vjVQYCp/output2.png" alt="output2" border="0"></a> 

2.GitHub User Finder:

Create an app which makes the call to the GitHub API (https://api.github.com/) and displays the following user's account details when any user searched by user name

•Name of the user

•The ID of the user

•Profile picture

•Link to the user's account

Note:There is no limit on details and creativity. You can add as many details as you can and create an attractive and interactive web page.

Implementation: In the javascript, the getGithubInfo function is used to make an instance of XMLMHttpRequest class and send a GET request using it. If the response is successful, showUser function will be called to set the content of h2 and two div elements in the div 'profile' with the user content. Otherwise, noSuchUser is called indicating that there is no such user to be displayed. After getting the input from user, the text box will be reset and the input will be put in function getGithubInfo. The html file is also modified in div so that the page can display the necessary information.

<a href="https://ibb.co/nBZt5z3"><img src="https://i.ibb.co/42935Ps/Screenshot-435.png" alt="Screenshot-435" border="0"></a>

<a href="https://ibb.co/ws2vJwq"><img src="https://i.ibb.co/ySx3hYC/Screenshot-436.png" alt="Screenshot-436" border="0"></a>

<a href="https://ibb.co/gdTmyMr"><img src="https://i.ibb.co/BGZcLVf/Screenshot-437.png" alt="Screenshot-437" border="0"></a>

<a href="https://ibb.co/mGbcbwS"><img src="https://i.ibb.co/xDX7X03/Screenshot-438.png" alt="Screenshot-438" border="0"></a>

<a href="https://ibb.co/XzjC6js"><img src="https://i.ibb.co/304CV4N/Screenshot-439.png" alt="Screenshot-439" border="0"></a>