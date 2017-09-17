# Manage state with @ngrx/store

#### Refactor your state to a single source of truth

***

* The store is a data base  
* Actions initiate writing to the DB
* Reducers are our tables in the data base.
* If we subscribe to a slice of state is like querying the data base  

***

**Preconditions:**  
- Install the `@ngrx/store` over npm and persist it to the package.json file.  
  `npm install --save @ngrx/store` 

***

## Implement the store

1. Setup StoreModule and IDB (interface for the app state) in `app.module.ts`.  
   Add imports, setup interface and constants and import in into the `AppModule`

```typescript
// app/app.module.ts

...
import {StoreModule} from '@ngrx/store';

export interface IDB {}

const reducer = {}

@NgModule({
  ...
  imports: [
    ...
    StoreModule.forRoot(reducer)
  ]
})
export class AppModule {

}
```

2. Setup actions to change the stores state.  
   In your `src/app` folder create a new folder called `ngrx`. In there create a new file `flight.actions.ts`.
   
   Actions are simple json objects containing at least a `type` property and often a `payload` property:
   ```typescript
   const action = { type: 'someString', payload: { someProp: 'someString', OtherProp: 12} }
   ```
   In This example we use a class for each action to make typing and creation of actions easier.
   
   Copy following code into `flight.actions.ts`

```typescript
// app/ngrx/flight.actions.ts

import {Action} from '@ngrx/store';
import {Flight} from '../core/api/models/flight';

export const FIND_FLIGHTS_SUCCESS = '[Flight] Find Success'

export class FindSuccessAction implements Action {
  type = FIND_FLIGHTS_SUCCESS;

  constructor(public payload: Flight[]) {
  }
}

export type Actions = FindSuccessAction
```

3. Setup a reducer that react to the actions and change the state
   In the `ngrx` folder create a new file `flight.reducer.ts`.  
   Create and interface, the initial state object and the reducer for our state branch flight.

```typescript
// app/ngrx/flight.reducer.ts

import {Flight} from '../core/api/models/flight';
import * as flight from './flight.actions';

// the interface for FlightState
export interface IFlightState {
  flights?: Flight[]
}

// initial state
export const initialFlightBranch: IFlightState = {
  flights: []
}

// reducers are our DB tables
export function flightReducer(state = initialFlightBranch, action: flight.Actions): any {
  switch (action.type) {
    case flight.FIND_FLIGHTS_SUCCESS:
      return {
        ...state,
        flights: action.payload
      }
    default:
      return state
  }
}
```

4. Register the reducer in `app.module.ts`

```typescript
// app/app.module.ts

...
import {flightReducer, IFlightState} from './ngrx/flight.reducer';

export interface IDB {
  // add state
  flightBranch: IFlightState
}

const reducer = {
  // apply the flightReducer to the state slice flightBranch
  flightBranch: flightReducer
}

@NgModule({
  ...
  imports: [
    // implement reducer
    StoreModule.forRoot(reducer),
  ],
  ...
})
export class AppModule {
}
```

5. Dispatch action if flights are searched and subscribe to state changes

```typescript
// app/pages/flight/services/flight.service.ts

...
import {Store} from '@ngrx/store';
import {IDB} from '../../../app.module';
import * as flight from '../../../ngrx/flight.actions';
import * as fromFlight from '../../../ngrx/flight.reducer';
// inject sore and connect state to view
...
constructor(
    private fr: FlightResource,
    // inject store
    private store: Store<IDB>
  ) {
    // this.flights$ = this._flights$.asObservable()
    // connect store to view
    this.flights$ = this.store.select<fromFlight.IFlightState>(state => state.flightBranch).select<Flight[]>(state => state.flights)
  }
...
find(from?: string, to?: string) {
    this._isFindPending$.next(true)
    this.fr.find(from, to)
      .subscribe(
        n => {
          // this.setFlights(n)
          // dispatch action
          this.store.dispatch(new flight.FindSuccessAction(n))
          ...
        },
        ... 
      }))
}
```

5.1 Remove unused properties and methods

```typescript
// app/pages/flight/services/flight.service.ts

export class FlightService {
  // remove _flights$
  // private _flights$: BehaviorSubject<Flight[]> = new BehaviorSubject([])
  readonly flights$: Observable<Flight[]>

...

  // remove setFlights method   
  // private setFlights(flights: Flight[]) {
  //   this._flights$.next(flights);
  // }

  find(from?: string, to?: string) {
...
```

Now you should be able to run the project. Test it!

## Bonus Exercise: Refactor the store select operations into a selector function.
   This are our "db querys". 

1 Create Selectors

```typescript
// app/ngrx/flight.reducer.ts

...
import {createSelector} from '@ngrx/store';
import {IDB} from '../app.module';

... 

// Selectors are our queries

function getFlightState(db: IDB): IFlightState {
    return db.flightBranch
}

export const getFlights = createSelector(
  getFlightState,
  (state: IFlightState) => state.flights
)

```

2. Use replace selector operations with selector function

```typescript
// app/pages/flight/services/flight.service.ts

// import {IFlightState} from '../../../ngrx/flight.reducer';
import * as fromFlight from '../../../ngrx/flight.reducer'
import {FindSuccessAction} from '../../../ngrx/flight.action';

@Injectable()
export class FlightService {
  ...
  constructor(...) {
    // implement selector function
    // this.flights$ = this.store.select<IFlightState>(state => state.flightPage).select<Flight[]>(state => state.flights)
    this.flights$ = this.store.select(fromFlight.getFlights)
  }
  ... 
 }
```



## Bonus Exercise: Implement findPending state to store

1. Create a action for find flights and find flights failed

```typescript
// app/ngrx/flight.action.ts
...
// add constants for action types
export const FIND_FLIGHTS = '[Flight] Find'
export const FIND_FLIGHTS_FAIL = '[Flight] Find Fail'

... 

// add classes for actions
export class FindAction implements Action {
  type = FIND_FLIGHTS;

  constructor(public payload?: any) {
  }
}

export class FindFailAction implements Action {
  type = FIND_FLIGHTS_FAIL;

  constructor(public payload?: any) {
  }
}

export type Actions = FindSuccessAction 
                      // extend 'Actions' type with new actions
                      | FindAction | FindFailAction

```

2. Add the flight reducers and selectors

2.1. Add extend IFlightState and initial state with findPending property

```typescript
// app/ngrx/flight.reducer.ts

export interface IFlightState {
  flights?: Flight[]
  // add property
  findPending?: boolean
}

export const initialFlightPage: IFlightState = {
  flights: [],
  // assign value
  findPending: false
}

... 

}


```

2.2. Add add cases in your reducer to react on the new actions.
Change the state of findPending accordingly to the related action 

```typescript
// flight.reducer.ts

export function flightReducer(state = initialFlightPage, action: flight.Actions): any {
  switch (action.type) {
    // implement case for FindAction
    case flight.FIND_FLIGHTS:
      return {
        ...state,
        findPending: true
      }
    case flight.FIND_FLIGHTS_SUCCESS:
      return {
        ...state,
        flights: action.payload,
        // adopt state
        findPending: false
      }
    // implement case for FindFailAction
    case flight.FIND_FLIGHTS_FAIL:
      return {
        ...state,
        findPending: false
      }
    default:
      return state
  }

}


```

2.3. Create a selector for the new state

```typescript
// flight.reducer.ts
...

export const getFindPending = createSelector(
  getFlightState,
  (state: IFlightState) => state.findPending
)

```

3. Add replace isFindPending and dispatch new actions

3.1. Replace isFindPending observable with new state selection

```typescript
// app/pages/flight/services/flight.service.ts

...

 constructor(...) {
    ...

    // this.isFindPending$ = this._isFindPending$.asObservable()
    this.isFindPending$ = this.store.select(fromFlight.getFindPending)
  }

...

```

3.1. Dispatch new actions and remove next of replaces Observable

```typescript
// app/pages/flight/services/flight.service.ts
...
  find(from?: string, to?: string) {
    // this._isFindPending$.next(true)
    this.store.dispatch(new flight.FindAction())
    this.fr.find(from, to)
      .subscribe(
        n => {
          this.store.dispatch(new flight.FindSuccessAction(n))
          // remove next on is
          // this._isFindPending$.next(false)
        },
        e => {
          // this._isFindPending$.next(false)
          this.store.dispatch(new flight.FindFailAction(e))
        })
  }
... 

}

```

3.2 Remove unused properties

```typescript
app/pages/flight/services/flight.service.ts

export class FlightService {

  readonly flights$: Observable<Flight[]>
  // remove it
  // private _isFindPending$: BehaviorSubject<boolean> = new BehaviorSubject(false)
  readonly isFindPending$: Observable<boolean>
```

Now you are done. Test your app!