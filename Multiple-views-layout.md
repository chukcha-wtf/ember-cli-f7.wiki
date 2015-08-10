Ember-cli-f7 comes with built-in support for multiple views layout. At the moment it supports 1 up to 3 views.

## Usage
Your main view should be wrapped into `{{f7-view name="main"}}` component and your secondary views should be wrapped either into `{{f7-view name="left"}}` or `{{f7-view name="right"}}` components.

Example usage of split-view:
```html
<!-- Views -->
{{#f7-views viewsCount=2}}
  {{#f7-view name="left"}}
    {{#f7-page-container}}
      {{#f7-page-content}}
        <div class="content-block-title">
          Navigational Sidebar Left
        </div>
        <div class="content-block">
          <p>Left Panel content here</p>
          <p>Material theme: {{f7.materialTheme}}</p>
          <p>iOs theme: {{f7.iosTheme}}</p>
          <p>Android: {{f7.isAndroid}}</p>
          <p>iOs: {{f7.isIOS}}</p>
        </div>
      {{/f7-page-content}}
    {{/f7-page-container}}
  {{/f7-view}}
  
  {{#f7-view name="main"}}    
    {{partial 'ios-navbar'}}
    <div class="pages">
      {{#f7-page-container}}
        {{liquid-outlet}}
      {{/f7-page-container}}
    </div>
    {{partial 'toolbar'}}
  {{/f7-view}}
{{/f7-views}}
```

If you wish your side view to be degraded into panel (automatically hide on mobile phones) - you could wrap your side view into `{{f7-panel}}` component:

```html
<!-- Views -->
{{#f7-views viewsCount=3}}

  <!-- Example usage of split-view with degradation to panel -->
  {{#f7-panel position="left" display="cover"}}
    {{#f7-view name="left"}}
      {{#f7-page-container}}
        {{#f7-page-content}}
          <div class="content-block-title">
            Navigational Sidebar Left
          </div>
        {{/f7-page-content}}
      {{/f7-page-container}}
    {{/f7-view}}
  {{/f7-panel}}
  
  <!-- Your main view, should have "view-main" class -->
  {{#f7-view name="main"}}
    <div class="pages">
      {{#f7-page-container}}
        {{liquid-outlet}}
      {{/f7-page-container}}
    </div>
  {{/f7-view}}

  {{#f7-panel position="right" display="reveal"}}
    {{#f7-view name="right"}}
      {{#f7-page-container}}
        {{#f7-page-content}}
          <div class="content-block-title">
            Navigational Sidebar Left
          </div>
        {{/f7-page-content}}
      {{/f7-page-container}}
    {{/f7-view}}
  {{/f7-panel}}
  
{{/f7-views}}
```

## Customizing
If you'll be using multiple views layout, additional class will be added automatically to your main view.
And classes `.view-left` and `.view-right` will be added to left/right view respectively.

If you'll be using multiple views without degradation to panel `.view-main-with-right-and-left`, `.view-main-with-right` or `.view-main-with-left` class will be added to `.main-view` depending on how many and which views you're planning to use.

If you're planning to use additional views with degradation to panel - you'll need to use `.degradation-view-main-with-right-and-left`, `.degradation-view-main-with-right` or `.degradation-view-main-with-left` for styling your css.

