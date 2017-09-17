# Encapsulate side effects with @ngrx/effects
####

***

**Preconditions:**  
Install the `@ngrx/effects` over npm and persist it to the package.json file.   
`npm install --save @ngrx/effects`

***

1. Setup EffectsModule in app module

```typescript
// app/app.module.ts

...
import {EffectsModule} from '@ngrx/effects';

...
const effects = []

@NgModule({
  ...
  imports: [
    ...
    EffectsModule.forRoot(effects)
  ]
})
export class AppModule {

}
```

2. Extend FlightFind Action to receive search params

```typescript
// app/ngrx/flight.action.ts
...
export class FindAction implements Action {
  ... 
  // constructor(public payload: any) {
  constructor(public payload: { from: string, to: string }) {
  }
}
```

3. Setup side effects 
  
3.1 In the `ngrx` folder create a new file called `flight.affects.ts`.
    Copy following code into this file.

```typescript
// app/ngrx/flight.effects.ts

import {Injectable} from '@angular/core';
import {Actions, Effect} from '@ngrx/effects';
import {Observable} from 'rxjs/Observable';
import {Action} from '@ngrx/store';
import * as flight from './flight.actions';
import {FlightResource} from '../core/api/resources/flight.resource';

@Injectable()
export class FlightEffects {

  @Effect()
  find$: Observable<Action> = this.actions$.ofType<flight.FindAction>(flight.FIND_FLIGHTS)
    // handle race conditions with switchMap
    .switchMap((action) => {
      const from = action.payload.from
      const to = action.payload.to
      // handle side effects here
      
    })

  constructor(private actions$: Actions) {
  }

}
```

3.2 Move side effects from your service to the effects file

    In your `flights.service.ts` copy & cut following code in your find method.
```typescript
// app/pages/flights/services/flight.service.ts

...
find(...) {
...
// Start copy & cut
this.fr.find(from, to)
      .subscribe(
        n => {
          this.store.dispatch(new flight.FindSuccessAction(n))
        },
        e => {
          this.store.dispatch(new flight.FindFailAction())
        })
// End copy & cut
}
```
Paste it in the `flight.effects.ts` file in the  find$ Effect and refactor it to it into the switchmap.
Also inject the `FlightResource` into the Effects service

```typescript
// app/ngrx/flight.effects.ts

... 
export class FlightEffects {

  // implement effect
  @Effect()
  // effects listen for actions
  find$: Observable<Action> = this.actions$.ofType<flight.FindAction>(flight.FIND_FLIGHTS)
    .switchMap((action) => {
      ...
      // handle side effects here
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

Finished. You refactored you side effects into ngrx effects. Test your app!