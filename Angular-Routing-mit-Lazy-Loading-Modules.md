## Lazy-loading

Lazy-loaded Module werden erst bei Bedarf geladen und sorgen damit für ein wesentlich schnelleres Antwortverhalten bei Start der Applikation. Der Preis dafür ist natürlich eine kleine Wartezeit beim ersten Aufruf des jeweiligen Moduls.

Die Routinginformationen für die Applikation werden im Module *app-routing.module.ts* angegeben.
Ein normaler Routing-Eintrag sieht wie folgt aus:

**app-routing.module.ts**
```
import {LoginComponent} from './core/components/login/login.component';

...

  {path: 'login', component: LoginComponent},
```
Der import erfolgt also schon bei Afruf der Applikation selbst.

Ein Lazy-Loading Routingeintrag sieht folgendermaßen aus:

**app-routing.module.ts**
```
  {
    path: 'kunde',
    loadChildren: () => import('./modules/kunde/kunde.module').then(m => m.KundeModule)
  },

...

@NgModule({
  imports: [RouterModule.forRoot(routes)],
  exports: [RouterModule]
})

```
_/modules/kunde/_**kunde-routing.module.ts**
```
  {
    path: '',
    component: KundeComponent,
    children: [
      {path: 'stammdaten', component: StammdatenComponent},
      {path: 'adressdaten', component: AdressdatenComponent},
      {path: 'legitimation', component: LegitimationComponent},
      {path: 'notizen', component: NotizenComponent},
    ]
  }

...

@NgModule({
  imports: [RouterModule.forChild(routes)],
  exports: [RouterModule]
})

```
Die Pfad angabe in **app-routing.module.ts** verweist auf das Feature-Module _kunde_ und im Router für das Feature-Module ist der Pfad leer. Weitere Subkomponenten werden über Child-Routes angesprochen.


## Pitfall

Feature-Modules mit lazy-loading **dürfen niemals** in einem anderen Module importiert werden (zb. _app-moduls.ts_). Ein statischer import eines solchen Modules bringt den Angular Router komplett durcheinander und eine Route auf
```
  {
    path: '',
    redirectTo: 'vorgang',
    pathMatch: 'full'
  },
```
führt zu dem unerwarteten Verhalten, daß zu dem **zuerst** importierten Feature-Module geroutet wird.

Dieses **Mystery-Routing** ist schwer zu verstehen, wenn man so einen import versehentlich reingebracht hat.
