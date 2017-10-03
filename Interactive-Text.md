## Usage
Import the Interactive Text module.  If you are using Angular CLI, you would put this code in your app.module.ts:

```
import { InteractiveTextModule } from 'ng2-edu';
```

You can now place the Flashcards component anywhere in your HTML:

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
          "before": "The",
          "clickable": "The",
          "after": "The",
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
| before | yes | Object | | |
| clickable | no | string | | |
| after | no | string | | |
| states | no | Object | | |
| incomplete, complete | no | Object | | |
| highlight | no | boolean | false | |
| replacement | no | boolean | false | |

