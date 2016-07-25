The ng2-webpack [Demo project](https://github.com/cmelion/ng2-webpack-demo-app) includes a simple [CRUD](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete) application that uses [MDL](https://getmdl.io/)

Issue:
* MDL augmented DOM effects are not applied consistently during state changes
* MDL augmented DOM effects are not applied during route changes

Solution:
```
    ngAfterViewInit() {
        // Ensure material-design-lite effects are applied
        componentHandler.upgradeDom();
    }
```


screenshot of demo:
![MDL styling](https://github.com/cmelion/images/raw/master/generator-ng2-webpack/redux-observable-demo.png)