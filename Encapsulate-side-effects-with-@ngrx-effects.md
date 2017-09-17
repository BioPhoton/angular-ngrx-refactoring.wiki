# Encapsulate side effects with @ngrx/effects
####

***

**Preconditions:**  
Install the `@ngrx/effects` over npm and persist it to the package.json file.   
`npm install --save @ngrx/effects`

***

1. Setup EffectsModule in app module

```typescript
//app.module.ts
import {EffectsModule} from '@ngrx/effects';

...
const effects = []

@NgModule({
  ...
  imports: [
    ...
    EffectsModule.forRoot(effects),
  ]
})
export class AppModule {

}
```

2. Extend FlightFind Action to receive search params

```typescript
// flight.action.ts
...
export class FindAction implements Action {
  ... 
  constructor(public payload: { from: string, to: string }) {
  }
}
```

3. Create a class to hold the flights side effects

3.1 Setup class FlightEffects
```typescript
// flight.effect.ts

import {Injectable} from '@angular/core';
import {Actions, Effect} from '@ngrx/effects';
import {Action} from '@ngrx/store';

@Injectable()
export class FlightEffects {
  
  constructor(private actions$: Actions) {
  }
  
}
```

3.2 Implement side effects

```typescript
// flight.effect.ts

... 
export class FlightEffects {

  // implement effect
  @Effect()
  // effects listen for actions
  find$: Observable<Action> = this.actions$.ofType<flight.FindAction>(flight.FIND_FLIGHTS)
    .switchMap((action) => {
      // handle side effects
      return this.fr.find(action.payload.from, action.payload.to)
        // and trigger another action by return a observable of action
        .map(flights => new flight.FindSuccessAction(flights))
        .catch((error) => {
          return Observable.of(new flight.FindFailAction(error))
        })
    });
  
  constructor(private actions$: Actions, 
              // inject FlightResource into constructor
              private fr: FlightResource) {
  }
  
}
```

4. Register side effects to EffectsModule by adding it to the effects constant

```typescript
// app.module.ts

...
import {FlightEffects} from './ngrx/flight.effect';
... 

const effects = [FlightEffects]
...

```
