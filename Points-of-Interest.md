## Usage
Import the Points of Interest module.  If you are using Angular CLI, you would put this code in your app.module.ts:

```
import { PointsOfInterestModule } from 'ng-edu';
```

Place the Points of Interest component anywhere in your HTML:

```
<edu-poi [data]="yourData" *ngIf="yourData"></edu-poi>
```

## Data
### Structure
Pass JSON data into the component through the [data] attribute. Example:

```
{
  "backgroundUrl": "assets/images/building.jpg",
  "points": [
    {
      "top": 7.5,
      "left": 57,
      "label": "Room 1",
      "route": "/room/1"
    },
    {
      "top": 50,
      "left": 50,
      "label": "Image",
      "imageUrl": "assets/images/image.jpg"
    },
    {
      "top": 100,
      "left": 100,
      "label": "YouTube Embed",
      "embedUrl": "https://www.youtube.com/embed/QH2-TGUlwu4"
    },
    {
      "top": 50,
      "left": 100,
      "label": "Text",
      "copy": "Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry's standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book."
    }
  ]
}
```
### Properties
| Name | Required | Type | Default | Description |
|-|-|-|-|-|
| backgroundUrl | yes | string | | The path to the image that will serve as the background and set the size of the display. |
| points | yes | Array | | |
| top | yes | number | 0 | The Y position in % of the clickable point. |
| left | yes | number | 0 | The X position in % of the clickable point. |
| label | yes | string | | This is the text label that appears on hover of the clickable point. |
| text | no | string | | The text that will appear inside a modal box when the point is clicked. |
| imageUrl | no | string | | The path to the image that will appear inside a modal box when the point is clicked. |
| embedUrl | no | string | | The path to the iframe media that will appear inside a modal box when the point is clicked. |
| route | no | string | | The router path to navigate to when the point is clicked. This will override the modal from opening. |

