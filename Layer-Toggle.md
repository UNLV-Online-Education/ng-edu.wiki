## Usage
Import the Layer Toggle module.  If you are using Angular CLI, you would put this code in your app.module.ts:

```
import { LayerToggleModule } from 'ng2-edu';
```

Place the Layer Toggle controls and display components anywhere in your HTML:

```
<edu-layer-toggle-display [data]="localData" *ngIf="localData"></edu-layer-toggle-display>
<edu-layer-toggle-controls [data]="localData" *ngIf="localData"></edu-layer-toggle-controls>
```

## Data
### Structure
Pass JSON data into the component through the [data] attribute. Example:

```
{
  "cumulative": false,
  "backgroundPath": "assets/images/human-body.jpg",
  "layers": [
    {
      "label": "hamstrings",
      "imagePath": "assets/images/muscles-hamstrings.png"
    },
    {
      "label": "hip rotators",
      "imagePath": "assets/images/muscles-hip-rotators.png"
    },
    {
      "label": "lower back",
      "imagePath": "assets/images/muscles-lower-back.png"
    }
  ]
}
```
### Properties
| Name | Required | Type | Default | Description |
|-|-|-|-|-|
| cumulative | no | boolean | false | If true, overlay layers will remain active until the user deselects. |
| backgroundPath | yes | string | | The path to the image that will serve as the background and set the size of the display. |
| layers | yes | Array | | |
| label | yes | string | | This is the text of the button that toggles the layers active state. |
| imagePath | yes | string | | The path to the image that will overlay the background when active. |

