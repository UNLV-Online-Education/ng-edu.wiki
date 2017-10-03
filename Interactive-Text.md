## Usage
Import the Interactive Text module.  If you are using Angular CLI, you would put this code in your app.module.ts:

```
import { InteractiveTextModule } from 'ng2-edu';
```

Place the Interactive Text component anywhere in your HTML:

```
<oe-interactive-text [data]="localData" *ngIf="localData"></oe-interactive-text>
```

## Data
### Structure
Pass JSON data into the component through the [data] attribute. Example:

```
{
  "paragraphs": [
    {
      "exercises": [
        {
          "before": "The text before ",
          "clickable": "the clickable text ",
          "after": "and the text that comes after.",
          "eduQuiz": {
            "sets": [
              {
                "intro": "Provide the correct answers for all questions.",
                "randomOrder": true,
                "questions": [
                  {
                    "question": "What is the correct answer?",
                    "answers": [
                      {
                        "text": "Correct",
                        "correct": true
                      },
                      {
                        "text": "Incorrect 1"
                      },
                      {
                        "text": "Incorrect 2"
                      },
                      {
                        "text": "Incorrect 3"
                      }
                    ],
                    "feedback": "Question feedback."
                  }
                ]
              }
            ],
            "feedback": "Quiz feedback."
          },
          "states": {
            "incomplete": {
              "highlight": true
            },
            "complete": {
              "highlight": true,
              "replacement": "mistake"
            }
          }
        }
      ]
    }
  ]
}
```
### Properties
| Name | Required | Type | Default | Description |
|-|-|-|-|-|
| paragraphs | yes | Array | | |
| exercises | yes | Array | | |
| before | no | string | | This is the text that appears before the clickable text. |
| clickable | no | string | | This is the text that, when clicked, will either immediately mark the exercise as "complete" or open a [quiz](quiz) in the sidebar. The quiz must be completed with 100% correctness for the exercise to be marked "complete."  |
| after | no | string | | This is the text that appears after the clickable text. |
| eduQuiz | no | Object | | This is the data used for the Quiz that opens in the sidebar. See [Quiz](quiz) docs for more documentation. |
| states | no | Object | | This configures the incomplete and complete states of each exercise. |
| incomplete, complete | no | Object | | |
| highlight | no | boolean | false | This determines whether or not the clickable text is highlighted in the incomplete and complete states. |
| replacement | no | string | | This is the text that will replace the clickable text once the exercise is in the complete state. |

