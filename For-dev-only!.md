Scales template have 5 SASS critical errors! To use this template with Stencil-CLI add/modify this files to patch this errors:

```scss
// assets/scss/dev-only.scss

$branding-size: 150px;
%meta-text {
  display: block;
}

@media screen and (max-width: 1039px) {
  %paragraph {
    font-family: $body-font-family;
    font-size: $body-font-size;
    -webkit-font-smoothing: antialiased;
    font-weight: $body-font-weight;
    line-height: 1.6;
  }

  %revealer-fade {
    display: none;

    &.visible,
    &.animating { display: block; }

    &.animating {
      opacity: 0;
      transition: all 0.4s $ease-out-quad;
    }

    &.visible { opacity: 1; }
  }
}

@media screen and (max-width: 1279px) {
  %meta-text {
    display: block;
  }
}
```

```scss
// assets/theme.scss

...
// Variables
@import "user-settings";
@import "variables";
@import "dev-only"; // add this line

// Utility
@import "lib/mixins";
@import "lib/extends";
...

```