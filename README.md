# knock
A Python program that allows the user to experience a knock-knock joke.
```
Knock, knock!
Who's there?
Iran.
Iran who?
Iran here. I'm tired!
(Joke source: https://classful.com/knock-knock-jokes-for-students-list)

Create string variable “name”; prompt user “What is your name?”; “name” gets input 
Create string variable “answer”; prompt user “Hi, {name}, do you want to hear a joke? (Y/N)”; 
convert input to uppercase with .upper() to ignore user input case 
If “answer” gets Y, print “Knock knock” 
    Create string variable “who”; prompt user; “who” gets input; convert input to uppercase with .upper() to ignore user input case  
    If “who” gets “who’s there?” print “Iran” 
        Create string variable “answer2”; prompt user; “answer2” gets input; convert input to uppercase with .upper() to ignore user input case  
        If “answer2” gets “Iran who?” print “Iran here. I’m tired!”  
        else print “You were supposed to say, “Iran who?”” 
    else print “You were supposed to say, “Who’s there?””  
else print “It was going to be really funny.”
```