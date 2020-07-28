## MOBILE - ICP -6

## This ICP is about Text to speech and speech to text Application. 

### In this ICP we have created a Medical Assistant Mobile Application where App should say Hello when you open the app and when you ask few questions it will reply with respective answers. This Application uses text to speech and speech to text features.

***

## Code 

### Main Activity

Here is the MainActivity java file where views of the app are written as shown below and it has an onCreate method where the code is written to say hello on opening the Application.

![](https://github.com/sowmyareddy14/MOBILE-ICP-6/blob/master/Documentation/m-1.PNG)

Here is the startVoiceInput method where it starts taking input as voice as soon as you click on the mic button.

![](https://github.com/sowmyareddy14/MOBILE-ICP-6/blob/master/Documentation/m-2.PNG)


Here is the OnActivityResult method where the actual code is written to answer the questions asked by the user.

* If the user says hello it will ask for the name and if you say your name it will store your name at editor level and reply back with your name.

* If the input of the user contains "not feeling good" phrase then it will reply with certain answer written in the code.

* If input asks for time it will reply with the current time.

* If user says thank you then it replies back thanking you with your name.

* If user input has "medicine" keyword then it replies with the answer written in code.

* If user asks for any other input other than this then it will reply back saying "sorry i can't help you with that".

![](https://github.com/sowmyareddy14/MOBILE-ICP-6/blob/master/Documentation/m-3.PNG)

![](https://github.com/sowmyareddy14/MOBILE-ICP-6/blob/master/Documentation/m-4.PNG)

## OUTPUTS 

### Here is the output displaying hello when you open the app.

![](https://github.com/sowmyareddy14/MOBILE-ICP-6/blob/master/Documentation/m-5.PNG)

### If user says hello it will ask you for the name

![](https://github.com/sowmyareddy14/MOBILE-ICP-6/blob/master/Documentation/m-6.PNG)

### If you say your name then it will store your name replies you back with the name.

![](https://github.com/sowmyareddy14/MOBILE-ICP-6/blob/master/Documentation/m-7.PNG)

### If you say "I'm not feeling good" it replies you back with some message asking to describe the symptoms.

![](https://github.com/sowmyareddy14/MOBILE-ICP-6/blob/master/Documentation/m-8.PNG)

### If you ask for medicine it will reply you with some message saying you should take this medicine.

![](https://github.com/sowmyareddy14/MOBILE-ICP-6/blob/master/Documentation/m-9.PNG)

### If you ask for time it will reply you with the current time.

![](https://github.com/sowmyareddy14/MOBILE-ICP-6/blob/master/Documentation/m-10.PNG)


### If you say thank you then it replies saying thank you too with your name.

![](https://github.com/sowmyareddy14/MOBILE-ICP-6/blob/master/Documentation/m-11.PNG)







