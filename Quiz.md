## Usage
Import the Quiz module.  If you are using Angular CLI, you would put this code in your app.module.ts:

```
import { QuizModule } from 'ng-edu';
```

Place the Quiz component anywhere in your HTML:

```
<edu-quiz [data]="yourData" *ngIf="yourData" (completed)="yourCustomFunction($event)"></edu-quiz>
```
## Event Emitter
On completion of the quiz, a "completed" event will be emitted with the quiz data and results.

## Data
### Structure
Pass JSON data into the component through the [data] attribute. Example:

```
{
  "feedback": "This is the text that will appear below the quiz after it has been completed.",
  "oneSetAtATime": false,
  "sets": [
    {
      "intro": "Select the correct answer",
      "randomOrder": true,
      "questions": [
        {
          "question": "Which choice is correct?",
          "image": "assets/images/goat.jpg",
          "alt": "a goat",
          "answers": [
            {
              "text": "Incorrect 1",
              "image": "assets/images/goat2.jpg",
              "alt": "another goat",
            },
            {
              "text": "Incorrect 2"
            },
            {
              "text": "Correct",
              "correct": true
            },
            {
              "text": "Incorrect 3"
            }
          ],
          "feedback": "This is why 'Correct' is correct."
        },
        {
          "question": "Which choices are correct?",
          "type": "checkbox",
          "answers": [
            {
              "text": "Incorrect 1"
            },
            {
              "text": "Correct 1",
              "correct": true
            },
            {
              "text": "Incorrect 2"
            },
            {
              "text": "Correct 2",
              "correct": true
            }
          ]
        }
      ]
    }
  ]
}
```
### Properties
| Name | Required | Type | Default | Description |
|-|-|-|-|-|
| feedback | no | string | | The text that is displayed after the quiz is completed. Can be set for the entire quiz or per question.  |
| oneSetAtATime | no | boolean | false | If true, will display the quiz one set at a time. |
| questions | yes | Array | | |
| question | no | string | | The question text. |
| image | no | string | | A path to an image. Can be added to questions and answer choices. |
| alt | no | string | | The image alt text. |
| type | no | string | | This can be set to "checkbox" in the case that you want a checkbox question type that has only one correct answer.  Otherwise the question type will be automatically determined based on the number of correct answers.  |
| answers | yes | Array | | |
| text | yes | string | | The answer text. |
| correct | no | boolean | false | Determines whether the answer choice is a correct answer. One correct answer will automatically make the question type "radio."

