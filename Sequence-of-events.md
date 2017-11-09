Every scene consists of a sequence of events for which an event language is designed in json. The sequence has eight types of events (text, backgroundChange, animation, quiz, open, drag, codeChallenge and end), each of which have certain requirements and options. Every event should have an ‘id’, ‘eventType’ and ‘data’ key. The id is a number, the eventType is the specific string that belongs to the event (text, backgroundChange, animation, quiz, open, drag, codeChallenge and end) and the data should be a json object which has some required keys and some optional keys.


The _text event_ shows the lines of text of the story. Every text event shows the text on one page, so the story should be divided to fit the text on the pages.
The data objects requires
* ‘content’: a string of the text that needs to be shown

Optionally the data object can have
* ‘contentColor’: a hexadecimal colour of the text
* ‘contentItalic’: a Boolean indicating whether the text should be italic

Below an example.

```json
{
    "eventType": "text",
    "data": {
       "content": "My name is Agent Sparrow. Well, my code name, that is.",
       "contentColor": "#1ee7e0",
       "contentItalic": "true"
    }
}
```


The _backgroundChange event_ changes the image of the background.
The data object requires
* ‘image’: a string of the name of the image for the new background
This event has no other options and will look like the example below.
```json
{
    "eventType": "backgroundChange",
    "data": {
       "image":"tech4learn_corridor.jpg"
    }
}
```


The _animation event_ can show several images after each other.
The data object requires
* “frames”: an ordered list of names of images it should show
* “fps”: the number for how many of the frames it should show per second
* “waitStart”: the number of seconds before it starts the animation
* “waitEnd”: the number of seconds after which the user can continue

This event also has no other options.
Example:
```json
{
    "eventType": "animation",
    "data": {
       "frames": [
         "tech4learn_duckSlide_1.jpg",
         "tech4learn_duckSlide_2.jpg",
         "tech4learn_duckSlide_3.jpg",
         "tech4learn_duckSlide_4.jpg",
         "tech4learn_duckSlide_5.jpg"
      ],
      "fps": 2,
      "waitStart": 1,
      "waitEnd": 1
    }
}
```


The _quiz event_ is one of the four possible question types. The quiz is a multiple choice question and can be about some code.
The data object requires
* “question”: the question as a string
* “answers”: a list of answers each as a string
* “correctAnswer”: the index of the right answer in the list of answers

Optionally, the following can be added
* "code": the code should be encoded to Base64 format and that string should be placed here
* “wrongAnswerResponse”: the line of text shown in case the answer is wrong
* “correctAnswerResponse”: the line of text shown in case the answer is correct
* “wrongAnswerResponseColor”
* “wrongAnswerResponseItalic”
* “correctAnswerResponseColor”
* “correctAnswerResponseItalic”

Example:
```json
{
    "id": 13,
    "data": {
        "hint": "Determine the data type of each part of the code between the brackets.",
        "answers": [
            "“122”, NAN",
            "5, error",
            " NaN, NaN",
            "NaN, 2"
        ],
        "question": [
            "What will the following code output to the console??",
            "console.log(1 + “2” + “2”);",
            "console.log(“A” - “B” + “2”)"
        ],
        "correctAnswer": "1",
        "wrongAnswerResponse": "That's okay, let's try again",
        "correctAnswerResponse": "Hot damn I am good!",
        "wrongAnswerResponseColor": "#1ee7e0",
        "wrongAnswerResponseItalic": "true",
        "correctAnswerResponseColor": "#1ee7e0",
        "correctAnswerResponseItalic": "true"
    },
    "eventType": "quiz"
}
```


The _open event_ type is another question type, namely the open ended questions. This question can be about a code snippet, but the answer can only be a number.
The data object requires
* “question”
* “correctAnswer”: has to be of type number

Optional are
* “code”: the code snippet should be encoded to Base64 format and that string should be placed here
* "correctAnswerResponse”
* "correctAnswerResponseColor"
* "correctAnswerResponseItalic”
* "wrongAnswerResponse"
* "wrongAnswerResponseColor"
* "wrongAnswerResponseItalic”

```json
{  
      "id":64,
      "eventType":"open",
      "data":{  
         "code":"dmFyIGNvdW50ZXI9….."
         "question":"What is the result of this program?",
         "correctAnswer":"125",
         "wrongAnswerResponse":"I am so dead",
         "correctAnswerResponse":"I. am. A. GENIUS!  SPARROW IS GOING TO SAVE THE DAY!",
         "wrongAnswerResponseColor":"#1ee7e0",
         "wrongAnswerResponseItalic":"true",
         "correctAnswerResponseColor":"#1ee7e0",
         "correctAnswerResponseItalic":"true"
       }
}
```


The _drag event_ is a drag and drop question. It is possible to have static lines of code and draggable lines of code. The draggable lines need to be dragged to the right place between the static lines. It is also possible to have the user drag all lines of a code snippet with the goal of placing them in the right order, since the draggable lines will be shuffled.
The required keys are
* “question”
* “code”: a string list of all the lines of the complete code snippet
* “draggable_indices”: the indices of the lines of code in the ‘code’ list that need to be draggable
* “extra”: a string list of extra lines of code to add to the draggable lines. This can be an empty list

Optional are
* “correctAnswerResponse"
* "correctAnswerResponseColor”
* "correctAnswerResponseItalic"
* "wrongAnswerResponse"
* “wrongAnswerResponseColor”
* "wrongAnswerResponseItalic"
An example:
```json
{
    "id": 42,
    "eventType": "drag",
    "data": {
               "question": "Drag the code pieces from the bottom list to the right places in the upper list to create the Hello World page.",
               "code":
                  ["var status = “closed”",
                  "var action = “open”",
                    "switch (action)",
                  "{case “lock”:",
                   "status = “locked”;",
                  "break;",
                  "case “open”:",
                    "status = “open”;",
                    "break,}"
                ],
      "draggable_indices":[3,4, 6, 7],
      "extra":["{care “var”:", "switch(status)"],
      "correctAnswerResponseColor":"#1ee7e0",
      "correctAnswerResponseItalic":"true",
      "wrongAnswerResponse":"I'm not going to get anywhere like this!",
      "wrongAnswerResponseColor":"#1ee7e0",
      "wrongAnswerResponseItalic":"true"
    }
}
```


The _codeChallenge event_ is the last question type. For this one an editor is shown with some initialized code. The user has to complete the code so it will have the correct output.
The required keys are
* "question"
* "initcode”: the code that needs to be shown in the editor. This also needs to be encoded to Base64 format, of which the string should be put here
* "answer": the desired output of the completed code
* "disallowLoops": Boolean for whether the user is allowed to use loops in the code or not

Optional are
* “correctAnswerResponse"
* "correctAnswerResponseColor”
* "correctAnswerResponseItalic"
* "wrongAnswerResponse"
* “wrongAnswerResponseColor”
* "wrongAnswerResponseItalic"

Example:
```json
{
   "eventType":"codeChallenge",
   "data":{
      "question":"Figure out the password to the laser grid admin panel.",
      "answer":6765,
      "disallowLoops":true,
      "correctAnswerResponse":"I&quot;ve cracked the password! Awesome. Self-high-five!",
      "correctAnswerResponseColor":"#1ee7e0",
      "correctAnswerResponseItalic":true,
      "initCode":"Ly8gVGhlIEZpYm9uYWNjaSB….”
   }
}
```


And lastly, the _end event_ shows the final page for a scene showing the score. The score will be shown automatically under the keys that need to be filled in manually.
This requires
* “banner”: a nice image fitting in with the story showing the scene is completed
* “content”: a message to show with the banner
An example
```json
{
   "id":68,
   "data":{
      "banner":"endBanner.png",
      "content":"You completed the scene with a total score of"
   },
   "eventType":"end"
}
```

Additionally, hints, feedback and other remarks can be added to the events by adding the ‘hint’ key to the data object. 
