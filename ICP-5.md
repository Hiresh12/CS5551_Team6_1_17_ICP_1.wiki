# Team Details
## Team-6
1. Hiresh Jakkala Bhaskar(class id - 17)
2. Bharath Kumar Eilane(class id - 12)
# Objective
1. To create an Android application to display the user's current location on google map with a marker on the map along with longitude and latitude.

# Google API Key
To Access Google Geocoding API, we need to get API key first.
Goto the following URL [https://developers.google.com/maps/documentation/android-api/current-place-tutorial](https://developers.google.com/maps/documentation/android-api/current-place-tutorial) 
![](https://github.com/Hiresh12/CS5551_Team6_1_17_ICP_1/blob/master/Documents/ICP_5/Documents/API_Key1.PNG)
* Select/Create a project to generate the API Key and add billing details.
Google will generate a API Key (Refer below image)
![](https://github.com/Hiresh12/CS5551_Team6_1_17_ICP_1/blob/master/Documents/ICP_5/Documents/API_Key2.PNG)
Copy the key and add it to your project,<br>
`<meta-data
            android:name="com.google.android.geo.API_KEY"
            android:value="@string/google_maps_key" />`
<br>
`'<string name="google_maps_key" templateMergeStrategy="preserve" translatable="false">
        AIzaSyCzqU-LhxgAnfqTiLEQLDQ7-9RTaVKozb8
    </string>'`
# Code Explanation
## UI
Code has been developed in Android Studio.
Edit text is used get username and password from the user.<br>
![](https://github.com/Hiresh12/CS5551_Team6_1_17_ICP_1/blob/master/Documents/ICP_4/Document/login_Input_Code.PNG)
![](https://github.com/Hiresh12/CS5551_Team6_1_17_ICP_1/blob/master/Documents/ICP_4/Document/phn_LoginPage.PNG)

Below code represent how to validate user's username and password as 'Hiresh'.
![](https://github.com/Hiresh12/CS5551_Team6_1_17_ICP_1/blob/master/Documents/ICP_4/Document/Login_Password_Change_Code.PNG)
![](https://github.com/Hiresh12/CS5551_Team6_1_17_ICP_1/blob/master/Documents/ICP_4/Document/Loginwithusername.PNG)

Intent class and start activity method is used to redirect from login to translate page.
![](https://github.com/Hiresh12/CS5551_Team6_1_17_ICP_1/blob/master/Documents/ICP_4/Document/Redirect_To_TranslatePage_Code.PNG)

Spinner class is used to display options of language to which the text has to be translated and input is to provided.<br>
![](https://github.com/Hiresh12/CS5551_Team6_1_17_ICP_1/blob/master/Documents/ICP_4/Document/Dropdown_UI_Code.PNG)

Below code represents how to bind values to the Spinner<br>
![](https://github.com/Hiresh12/CS5551_Team6_1_17_ICP_1/blob/master/Documents/ICP_4/Document/DropDown_Binding_Code.PNG)

Language Class is created. It has two variables Language name and code. Value binded to the spinner is of type Language.<br>
![](https://github.com/Hiresh12/CS5551_Team6_1_17_ICP_1/blob/master/Documents/ICP_4/Document/Language_Class.PNG)

Once user click convert button. Translate method will be called. In that i have read the i/p and o/p languages from spinner , text and sends it to the API and displays the translated text to user.<br>
![](https://github.com/Hiresh12/CS5551_Team6_1_17_ICP_1/blob/master/Documents/ICP_4/Document/ReadingDropDownValue_Code.PNG)
API URL : "https://translate.yandex.net/api/v1.5/tr.json/translate?" +
                "key=trnsl.1.1.20151023T145251Z.bf1ca7097253ff7e." +
                "c0b0a88bea31ba51f72504cc0cc42cf891ed90d2&text=" + sourceText +"&" +
                "lang="+fromLang+"-"+toLang+"&[format=plain]&[options=1]&[callback=set]"

# Output
![](https://github.com/Hiresh12/CS5551_Team6_1_17_ICP_1/blob/master/Documents/ICP_4/Document/appUI_Output.PNG)

Button is created in translate_Activity for logout function.
![](https://github.com/Hiresh12/CS5551_Team6_1_17_ICP_1/blob/master/Documents/ICP_4/Document/Logout_Button.PNG)

Once the logout button is clicked it will trigger logout method.
Intent class and start activity method is used to redirect from translate to login page.
![](https://github.com/Hiresh12/CS5551_Team6_1_17_ICP_1/blob/master/Documents/ICP_4/Document/Logout_Code.PNG)


# Conclusion
Finally Android app has been developed to display user's current location in google map.

## Video Link 
https://youtu.be/KX13Q4YvyjU