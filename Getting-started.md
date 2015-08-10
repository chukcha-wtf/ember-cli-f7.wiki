Ember-cli-f7 addon provides easy integration of [Framework7](http://www.idangero.us/framework7) library with [Ember.js](http://emberjs.com).

Framework7 is full featured HTML framework for building iOS & Android apps which comes with predefined Android and iOS theme styles.

At the moment ember-cli-f7 following Framework7 features:

- iOS and Android themes
- views
- navbar
- search bar
- swipeout
- endless scrolling
- pull to refresh
- sortable
- virtual views
- route transition animations

# Getting started

## Installation
```
  npm install --save-dev ember-cli-f7
  ember g ember-cli-f7
```

## Environment configuration
Because Framework7 uses images as base64 data and highly relies on inline styles
you'll need to configure your `contentSecurityPolicy` settings:
```javascript
// config/environment.js
    contentSecurityPolicy: {
      'img-src': "'self' data:",
      'style-src': "'self' 'unsafe-inline'"
    },
```

## Application template
To make styles properly work on mobile devices you will need to add following meta tags 
to your `index.html` file:
```html
    <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, minimum-scale=1, user-scalable=no, minimal-ui">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <!-- Status bar style (iOS only) -->
    <meta name="apple-mobile-web-app-status-bar-style" content="black">
    <!-- Color theme for statusbar (Android only) -->
    <meta name="theme-color" content="#2196f3">
```

The second step will be creating an `application.hbs` layout.

**notice:** depending on theme selected you'll need to place navbar component either inside `f7-view` (for iOS theme) or inside `f7-page-container` (for Material theme). 
To make things easier we recommend creating `ios-navbar` and `material-navbar` partials like following:
```html
<!-- ios-navbar -->
{{#if f7.iosTheme}}
  {{f7-navbar currentPath=currentPath}}
{{/if}}
```
```html
<!-- material-navbar -->
{{#if f7.materialTheme}}
  {{f7-navbar currentPath=currentPath}}
{{/if}}
```

And calling them respectively in your `application.hbs` template:
```html
<!-- Views -->
{{#f7-views viewsCount=2}}

  <!-- Example usage of split-view with degradation to panel -->
  {{#f7-panel position="left" display="cover"}}
    {{#f7-view name="left"}}
      {{#f7-page-container}}
        {{#f7-page-content}}
          <div class="content-block-title">
            Navigational Sidebar Left
          </div>
          <div class="content-block">
            <p>Right Panel content here</p>
            <p>Material theme: {{f7.materialTheme}}</p>
            <p>iOs theme: {{f7.iosTheme}}</p>
            <p>Android: {{f7.isAndroid}}</p>
            <p>iOs: {{f7.isIOS}}</p>
          </div>
        {{/f7-page-content}}
      {{/f7-page-container}}
    {{/f7-view}}
  {{/f7-panel}}
  
  <!-- Your main view, should have "main" attribute -->
  {{#f7-view name="main"}}
    
    {{partial 'ios-navbar'}}
    
    <div class="pages">
      <!-- Pages container -->
      {{#f7-page-container}}

        {{liquid-outlet}}

      {{/f7-page-container}}
    </div>

    {{partial 'toolbar'}}

  {{/f7-view}}
{{/f7-views}}
```

## Transitions
We're using [liquid-fire](https://github.com/ef4/liquid-fire) for transition animations between pages. 
To make them work - you'll need to add `app/transition.js` file with defined transitions
```javascript
// app/transition.js
import config from 'dummy/config/environment';

const isMetro = config.framework7 && config.framework7.theme === 'material';

const pageTransitionDirection = isMetro ? 'toUp' : 'toLeft';
const pageTransitionBack = isMetro ? 'crossFade' : 'toRight';
const transitionDuration = isMetro ? 200 : 300;

const transitionWithReverse = function(route) {
  this.transition(
    this.toRoute(route),
    this.use(pageTransitionDirection, { duration: transitionDuration }),
    this.reverse(pageTransitionBack, { duration: transitionDuration })
  );  
};

export default function(){

  transitionWithReverse.call(this, 'somePath');
  // you'll need to call this function for each page in your router.js
  
  // this code is used for animated navbar on iOS devices
  if (!isMetro) {
    this.transition(
      this.childOf(".navbar"),
      this.toValue(true),
      this.use('crossFade', {duration: transitionDuration})
    );
  }
}
```

## Navbars
As been pointed previously we're using liquid-fire for animating navbar transitions that's why `{{f7-navbar}}` component contents `{{liquid-outlet 'navbar'}}`. Therefore you'll need to explicitly render your navbar template in your route's `renderTemplate` function.

To make things easier we've created `f7-route` mixin which you can include in any of your routes and it'll handle navbar rendering for you.

To do so, import `f7-route` mixin in your route:
```javascript
// routes/index.js
import Ember from 'ember';
import F7Route from 'ember-cli-f7/mixins/f7-route';

export default Ember.Route.extend(F7Route, {
  // route content here...
});
```

And create your `index-navbar.hbs` file:
```html
<div class="navbar-inner">
  <div class="left">
    {{f7-toggle-panel direction="right"}}
  </div>
  <div class="center sliding">Awesome App</div>
</div>
```

## Page content
Content on each of your pages will need to be wrapped by `{{f7-content}}` block which supports a bunch of callbacks:
```html
<!-- index.hbs -->
{{#f7-page-content}}
  <div class="content-block-title">Welcome To My Awesome App</div>
  <div class="list-block">
    <ul>
      {{#each items as |item|}}
        {{#f7-swipeout}}
          <div class="swipeout-content">
            <a href="#" class="item-link item-content" {{action 'goTo' item}}>
              <div class="item-inner">
                <div class="item-title">{{item}}</div>
              </div>
            </a>
          </div>
          <!-- Swipeout actions right -->
          <div class="swipeout-actions-right">
            <!-- Swipeout actions links/buttons -->
            <a href="#">Action 1</a>
            <a href="#" class="swipeout-delete swipeout-overswipe" {{action 'deleteItem' item on='click'}} >Delete</a>
          </div>
          <!-- Sortable handler element -->
          <div class="sortable-handler"></div>
        {{/f7-swipeout}}
      {{/each}}
    </ul>
  </div>
{{/f7-page-content}}
```

That's it, you're ready to go.
