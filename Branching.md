## Usage
Import the Branching module.  If you are using Angular CLI, you would put this code in your app.module.ts:

```
import { BranchingModule } from 'ng-edu';
```

You can now place the Branching component anywhere in your HTML:

```
<edu-branching [data]="yourData" *ngIf="yourData"></edu-branching>
```

## Data
### Structure
Pass JSON data into the component through the [data] attribute. Example:

```
[
  {
    "id": 0,
    "data": {
      "title": "Node 1 Title",
      "text": "Welcome to the first node",
      "image": "assets/images/image.jpg",
      "html": "<p>My custom html!</p>"
    },
    "choices": [
      {
        "text": "Choice 1",
        "id": 1
      },
      {
        "text": "Choice 2",
        "id": 2
      }
    ]
  },
  {
    "id": 1,
    "data": {
      "title": "Node 2 Title",
      "text": "Welcome to the second node",
      "image": "assets/images/image2.jpg"
    },
    "choices": [
      {
        "text": "Choice 1",
        "id": 2
      }
    ]
  },
  {
    "id": 2,
    "retry": true,
    "data": {
      "title": "Node 2 Title",
      "text": "It's over, man."
    }
  }
]
```
### Properties
| Name | Required | Type | Default | Description |
|-|-|-|-|-|
| id | yes | number | | The id of the node. |
| retry | no | boolean | false | If set to true, the user will be presented a button to retry the branching activity from the beginning. |
| data | yes | Object | | |
| title | no | string | | The title of the node wrapped in <h4> tags. |
| text | no | string | | The text of the node. |
| image | no | string | | The path to an image you want displayed on the node. |
| alt | no | string | | The alt text for the image. |
| html | no | string | | Write HTML in addition to or in lieu of the above for custom formatting of content. |
| choices | no | Array | | If there are no choices defined, it will be assumed that the node is an ending point. |
| text | yes | string | | The text of the choice. |
| id | yes | number | | The id of the node you want to navigate to. |

