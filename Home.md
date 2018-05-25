Welcome to the 2018-05-angular-workshop-bad-lippspringe wiki!


```
git clone https://github.com/angular-schule/book-rating-ngrx.git
```
-----

```
npm install --save @progress/kendo-angular-grid @progress/kendo-angular-dropdowns @progress/kendo-angular-inputs @progress/kendo-angular-dateinputs @progress/kendo-data-query @progress/kendo-angular-intl @progress/kendo-angular-l10n @progress/kendo-drawing @progress/kendo-angular-excel-export @progress/kendo-angular-buttons rxjs-compat@6
```

----


Swagger CLI: https://github.com/angular-schule/2018-05-angular-workshop-bad-lippspringe/files/2038367/swagger-codegen.zip

```
java -jar swagger-codegen-cli.jar generate -i https://api.angular.schule/swagger.json -l typescript-angular -o ./code -c options.json
```

```
java -jar swagger-codegen-cli.jar generate -i https://api.angular.schule/swagger.json -l typescript-angular -o ./code --additional-properties npmName=@angular-schule/book-monkey-api,snapshot=true,ngVersion=6.0.0
```

```ts
private settings = {
    authServer: 'https://angular-schule.eu.auth0.com',
    clientId: 'myb1GOMpODqAaBnS51F9YWhzL13pSyfx',
    redirectUri: 'http://localhost:4200',
    audience: 'https://api.angular.schule'
};

authorize() {
  const url = `${this.settings.authServer}/authorize?` +
    'response_type=token&' +
    `redirect_uri=${this.settings.redirectUri}&` +
    `client_id=${this.settings.clientId}&` +
    `audience=${this.settings.audience}`;

  location.href = url;
}
```


```ts
  handleAuthentication() {
    this.route.fragment.pipe(
      filter(e => !!e),
      map(fragment => new URLSearchParams(fragment).get('access_token'))
    ).subscribe(token => {
        console.log('Token:', token);
        localStorage.setItem('access_token', token);
        window.location.hash = '';
      });
  }
```

```ts
// token.interceptor.ts
import { HttpHandler, HttpInterceptor, HttpRequest } from '@angular/common/http';
import { Injectable } from '@angular/core';

@Injectable()
export class TokenInterceptor implements HttpInterceptor {

  intercept(req: HttpRequest<any>, next: HttpHandler) {
    const token = sessionStorage.getItem('access_token');
    const authRequest = req.clone({
      headers: req.headers.set('Authorization', `Bearer ${token}`)
    });

    return next.handle(authRequest);
  }
}
```