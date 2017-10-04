## Usage
Import the Flashcard module.  If you are using Angular CLI, you would put this code in your app.module.ts:

```
import { FlashcardModule } from 'ng-edu';
```

You can now place the Flashcards component anywhere in your HTML:

```
<edu-flashcards [data]="localData" *ngIf="localData"></edu-flashcards>
```

## Data
### Structure
Pass JSON data into the component through the [data] attribute. Example:

```
{
  "shuffle": true,
  "cards": [
    {
      "front": {
        "text": "Front text goes here.",
        "image": "assets/images/example.jpg",
        "alt": "This is an example image",
        "html": "<p><em>Some html!</em></p>",
        "disableCentering": false
      },
      "back": {
        "text": "Back text goes here.",
        "image": "assets/images/example.jpg",
        "alt": "This is an example image",
        "html": "<p><em>Some html!</em></p>",
        "disableCentering": true
      }
    }
  ]
}
```
### Properties
| Name | Required | Type | Default | Description |
|-|-|-|-|-|
| shuffle | no | boolean | false | Shuffles the card order if set to `true`. |
| cards | yes | Array | | |
| front, back | yes | Object | | |
| text | no | string | | The text on the card. |
| image | no | string | | The path to an image you want on the card. |
| alt | no | string | | The alt text for the image. |
| html | no | string | | Use custom HTML in addition to or in lieu of the above for custom formatting of content. |
| disableCentering | no | boolean | false | The vertical centering of the card content is switched on and off with this property. If you have a lot of content on one side of the card, setting this to true will enable a scrollbar and prevent the top and bottom of the content from being clipped by the boundaries of the card. |

