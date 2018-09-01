# Team Details
## Team-6
1. Hiresh Jakkala Bhaskar(class id - 17)
2. Bharath Kumar Eilane(class id - 12)
# Objective
To create a web page that should have two text fields to get state code and city name as inputs and pass that input through API call and get weather update like temperature and condition as response and display it in the web page.
# Input
Input has been taken through two text fields as state code and city name.
Example :
State code - MO
City - Kansas city
# Output
Output should have temperature and weather condition of a particular city for next 5 hours.
![](https://github.com/Hiresh12/CS5551_Team6_1_17_ICP_1/blob/1c980ea5ec2cef0f0cc543a46ef79b13cc679047/Documents/ICP_2/Document/WebPage_Screenshot.PNG)
# Code Explanation
## UI
UI code has been developed using HTML and Bootstrap framework.
HTML text elements are used to get inputs and aligned in table structure.
HTML table element is used to show the output.
![](https://github.com/Hiresh12/CS5551_Team6_1_17_ICP_1/blob/master/Documents/ICP_2/Document/UI_Code.PNG)  
![](https://github.com/Hiresh12/CS5551_Team6_1_17_ICP_1/blob/master/Documents/ICP_2/Document/InitialPage.PNG)
## API Call
Angular Http call is implemented which will send request to the server and gets a response from the server. AngularJS ng-model is used to bind the input values to the variables and will be send along with request URL.
![](https://github.com/Hiresh12/CS5551_Team6_1_17_ICP_1/blob/master/Documents/ICP_2/Document/AngularJS_APICall.PNG) 
## Output
Used Angular ng-repeat directive to display output data in table.
![](https://github.com/Hiresh12/CS5551_Team6_1_17_ICP_1/blob/master/Documents/ICP_2/Document/WebPage_Screenshot.PNG) 
## UI Validation
Validation is implemented to alert user if State or city textbox is left blank.
![](https://github.com/Hiresh12/CS5551_Team6_1_17_ICP_1/blob/master/Documents/ICP_2/Document/Validation_code.PNG)
![](https://github.com/Hiresh12/CS5551_Team6_1_17_ICP_1/blob/master/Documents/ICP_2/Document/JavaScript_Validation.PNG)
## Error Handling
Exceptions are handled if city or state is given incorrectly.
![](https://github.com/Hiresh12/CS5551_Team6_1_17_ICP_1/blob/master/Documents/ICP_2/Document/ErrorHandling.PNG)
# Conclusion
Finally web page has been created to display weather conditions of a city with the help of Angular http call. In this project, I have learnt few AngularJS concepts and how to use them.
# References
Learnt AngularJS from https://www.w3schools.com/angular
API Reference - http://api.wunderground.com/api/4bbbc25f4f5946dd/hourly/q/state%20code/cityname.json


 
