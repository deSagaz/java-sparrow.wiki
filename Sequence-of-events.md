Every scene consists of a sequence of **events**, for which an event language was designed in json. Every event has an `eventType` and a `data` key.
- `eventType` is the specific string that belongs to the event (such as `text`, `backgroundChange`, `animation`, etc.).
- `data` should contain a json object appropriate for the event type. Each event type has certain required and optional parameters, documented here.

## text
The `text` shows lines of text on the screen. Every text event shows the provided text on one page, so the story should be divided to fit the text on the pages.

The data object requires:
* `content`: a string of the text that needs to be shown

Optionally the data object can have:
* `contentColor`: a hexadecimal colour of the text _(default: white)_
* `contentItalic`: a Boolean indicating whether the text should be italic _(default: off)_
* `code`: the code should be encoded in Base64 format - that string should be placed here; is displayed below text

### Example:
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

## backgroundChange
The `backgroundChange` event changes the image in the background.

The data object requires:
* `image`: a string of the name of the image (plus extension) for the new background.

This event has no optional options.

### Example:
```json
{
    "eventType": "backgroundChange",
    "data": {
       "image":"tech4learn_corridor.jpg"
    }
}
```

## animation
The `animation` event can show several images after each other.

The data object requires:
* `frames`: an list of names of images it should show in order
* `fps`: the number for how many of the frames it should show per second
* `waitStart`: the number of seconds before it starts the animation
* `waitEnd`: the number of seconds after which the user can continue

This event has no optional options.

### Example:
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

## quiz
The `quiz` event is one of the possible question types. The quiz is a multiple choice question and can be about some code.

The data object requires:
* `question`: the question as a string
* `answers`: a list of answers each as a string
* `correctAnswer`: the index of the right answer in the list of answers

Optionally, the following can be added:
* `code`: the code should be encoded in Base64 format - that string should be placed here
* `wrongAnswerResponse`: a branch of other events if given answer was wrong
* `correctAnswerResponse`: a branch of other events if given answer was correct

### Example:
```json
{
    "eventType": "quiz",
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
        "wrongAnswerResponse": [
            {
                "eventType": "text",
                "data": {
                    "content": "Ah, that's a bummer...",
                    "contentColor": "#1ee7e0",
                    "contentItalic": "true",
                    "hint": "You can read up on JS data types at the MDN"
                }
            },
            {
                "eventType": "text",
                "data": {
                    "content": "Well, let's keep faith!",
                    "contentColor": "#1ee7e0",
                    "contentItalic": "true"
                }
            }
        ],
        "correctAnswerResponse": [
            {
                "eventType": "text",
                "data": {
                    "content": "Awesome!",
                    "contentColor": "#1ee7e0",
                    "contentItalic": "true"
                }
            }
        ],
    }
}
```

## open
The `open event` type is another question type, namely the open ended questions. This question can be about a code snippet, but the answer can only be a number.

The data object requires:
* `question`: the question as a string
* `correctAnswer`: has to be of type number

Optionally, the following can be added:
* `code`: the code should be encoded in Base64 format - that string should be placed here
* `wrongAnswerResponse`: a branch of other events if given answer was wrong
* `correctAnswerResponse`: a branch of other events if given answer was correct

```json
{  
    "eventType":"open",
    "data": {  
        "code":"dmFyIGNvdW50ZXI9...",
        "question":"What is the result of this program?",
        "correctAnswer":"125",
        "wrongAnswerResponse": [
            {
                "eventType": "text",
                "data": {
                    "content": "What is this, agent? Let's try another one...",
                    "hint": "You can read up on JS data types at the MDN"
                }
            }
        ],
        "correctAnswerResponse": [
            {
                "eventType": "text",
                "data": {
                    "content": "I am impressed. But, can you handle this one:"
                }
            }
        ],
       }
}
```

## drag
The `drag` event is a drag-and-drop question. It is possible to have static lines of code and draggable lines of code. The draggable lines need to be dragged to the right place between the static lines. It is also possible to have the user drag all lines of a code snippet with the goal of placing them in the right order, since the draggable lines will be shuffled.

The data object requires:
* `question`: the question as a string
* `lines`: a string list of all the lines of the complete code snippet
* `draggableLines`: the indices of the lines of code in the ‘code’ list that need to be draggable
* `extraLines`: a string list of extra lines of code to add to the draggable lines. This can be an empty list

Optionally, the following can be added:
* `wrongAnswerResponse`: a branch of other events if given answer was wrong
* `correctAnswerResponse`: a branch of other events if given answer was correct

### Example:
```json
{
    "eventType": "drag",
    "data": {
        "question": "Drag the code pieces to open the elevator door.",
        "code": [
        	"var status = “closed”",
            "var action = “open”",
            "switch (action)",
            "{case “lock”:",
            "status = “locked”;",
            "break;",
            "case “open”:",
            "status = “open”;",
            "break,}"
        ],
        "draggable_indices":[3, 4, 6, 7],
        "extra":[
        	"{care “var”:",
        	"switch(status)"
        ],
	"wrongAnswerResponse": [
            {
                "eventType": "text",
                "data": {
                    "content": "That is a tough one... How much longer will I be in this place..."
                }
            }
        ],
        "correctAnswerResponse": [
            {
                "eventType": "text",
                "data": {
                    "content": "You really do have a knack for this, Sparrow! Time to run!"
                }
            },
            {
                "eventType": "end",
                "data": {
                    "content": "Let's survive just a bit longer..."
                }
            }
        ],
    }
}
```

## codeChallenge
The `codeChallenge` event is the most challenging question type. For this one an editor is shown with some initial code. The user has to complete the code so it will have the correct output.

The data object requires:
* `question`: the question as a string
* `code`: the code should be encoded in Base64 format - that string should be placed here
* `answer`: the desired output of the completed code
* `disallowLoops`: Boolean for whether the user is allowed to use loops in the code or not

Optionally, the following can be added:
* `wrongAnswerResponse`: a branch of other events if given answer was wrong
* `correctAnswerResponse`: a branch of other events if given answer was correct

### Example:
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
      "code":"Ly8gVGhlIEZpYm9uYWNjaSB….”
   }
}
```

## end
And lastly, the `end` event shows the final page for a scene, showing the score. The score will be shown automatically under the keys that need to be filled in manually.

The data object requires:
* `content`: a message to show with the banner (as string)

Optionally, the following can be added:
* `banner`: a nice image fitting in with the story showing the scene is completed (default JS-themed image otherwise)

### Example
```json
{
   "data":{
      "banner":"endBanner.png",
      "content":"You completed the scene with a total score of"
   },
   "eventType":"end"
}
```

## Generic event properties

The following attributes work on all event types:
* `contentColor`: a hexadecimal colour of the text _(default: white)_
* `contentItalic`: a Boolean indicating whether the text should be italic _(default: off)_
* `hint`: Hints, feedback and other remarks can be added to the events by adding the `hint` key to the data object. 
* `code`: the code should be encoded in Base64 format - that string should be placed here; is displayed below main text