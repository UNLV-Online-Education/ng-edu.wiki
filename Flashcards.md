## Usage
Import the Flashcard module.  If you are using Angular CLI, you would put this code in your app.module.ts:

```
import { FlashcardModule } from 'ng2-edu';
```

You can then place the Flashcards component anywhere in your HTML:

```
<oe-flashcards [data]="localData" *ngIf="localData"></oe-flashcards>
```

## JSON Data Structure

```
{
  "test": "test"
}
```

