# Enable @ngrx/store-devtools

**Preconditions:**  
- Download the [Redux DevTools Extension](http://extension.remotedev.io/) for your browser and install it.
  In this example i ues [Chrome](https://www.google.com/chrome/browser/desktop/index.html) as my browser.
- After installing and restarting the browser you should see a small icon in the top right corner of your browser header.
  like this:  
![ngrx/store-devtool](https://raw.githubusercontent.com/BioPhoton/angular-ngrx-refactoring/master/resources/chrome-ngrx-dev-tools-ion.PNG)
- On click it opens a menu where you have several options visible. 
  Click on the Open Remote DevTools option. Now you should see a window like this.
- After the installing and testing to open DevTools in our browser we can start to implement it in our application.
- One last step to do is to install the @ngrx/dev-tools over npm and persist it to the package.json file.  
  `npm install --save @ngrx/store-devtools`

![ngrx-devtools-plugin-remote-view](https://raw.githubusercontent.com/BioPhoton/angular-ngrx-refactoring/master/resources/chrome-ngrx-dev-tools-remote-dev-window.PNG
)

***

1. Setup StoreDevtoolsModule in app module

```typescript
// app/app.module.ts

...
import {StoreDevtoolsModule} from '@ngrx/store-devtools';

export interface IDB {}
...
const reducer = {}

@NgModule({
  ...
  imports: [
    ...
    StoreDevtoolsModule.instrument({
          maxAge: 10 //  Buffers the last 10 states
    })
  ]
})
export class AppModule {

}
```

Now you should see the history of state changes in you dev tools.

