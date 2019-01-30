The Clarity theme makes use of Stylus Mixins in order to keep the code DRY and easy to work with. All mixins are documented in the code but that documentation, along with examples exist here as well for reference.

## ff-title()

```css
ff-title() {
  font-family: 'nta', sans-serif;
  font-weight: bold;
}
```

This mixin is used on headers to make the elemement use the correct font and font-weight.

## ff-body()

```css
ff-body() {
  font-family: 'nta', sans-serif;
  font-weight: normal;
  font-size: $bodyCopy;
  line-height: $lineHeight*1.6;
  margin-bottom: $bodyCopy;
}
```

Similar to ff-title() this mixin is to be used anywhere that standard body-copy is expected.

## real-list(type)

```css
real-list(type = 'ol') {
  ff-body();
  margin-left: $spacing*4;
  li {
    if(type == 'ul') { list-style: disc; }
    if(type == 'ol') { list-style: decimal; }
  }
}
```

The reset stylesheet removes the standard list-styling from all ``ul``, ``ol`` elements, if you use this on a ``ul`` it will restore it to a regular 'disc' style list type. 

You can also use it in an ``ol`` element by using it as ``real-list('ol')``

## widget(padding, margin)

```css
widget(padding = $spacing, margin = 0 0 $spacing 0) {
  position: relative;
  background-color $light;
  padding: padding;
  margin: margin;
}
```

Applies a common 'widget' style to an element, most commonly used, on 'widget' components, hence the name. The margin and padding can also be altered if required.

## cms-fixes()

```css
cms-fixes() {
  // If certain empty elements are added in the CMS. Simply don't show them.
  p:empty,
  a:empty,
  ul:empty,
  ol:empty,
  table:empty,
  h1:empty,
  h2:empty,
  h3:empty,
  h4:empty,
  h5:empty,
  h6:empty,
  li:empty {
    display:none;
  }

  //for some reason, an editor added an iFrame. This should not be allowed and so this will hide any future iframes they add
  iframe {
    display: none !important;
  }
}
```

This mixin is likely to change a lot as its purpose is to fix issues inside elements that are editable in the cms. In fact any editable content area that allows rich text editing should utilise this mixin.

## button(bgc) 

```css
button(bgc) {
  display: inline-block;
  color: $light;
  background-color: bgc;
  padding: $spacing $spacing*3;
  border: 0;
  font-size: $bodyCopy;
  cursor: pointer;
  text-decoration:none;
  &:hover {
    color: $light;
    background-color: darken(bgc, 20%);
  }
  &.disabled {
    cursor: auto;
    background: desaturate(bgc, 60%);
    opacity: .6;
  }
}
```

Converts any element this is applied to into a button using a common style. The colour of the button can be set by using the 'bgc' argument, you can use either a hex string value,  a variable or another mixin that returns a colour.

e.g. ``button($primary)`` or ``button('#6699CC')`` will create buttons using those colours.

## agency-color(mode, opacity, color)

```css
agency-color(mode, opacity, color) {
  if(mode == 'bg') { background-color: color }
  if(mode == 'fadebg') { background-color: rgba(color, opacity) }
  if(mode == 'fg') { color: color }
  if(mode == 'fadefg') { color: rgba(color, opacity) }
  if(mode == 'bdr') { border-color: color }
  if(mode == 'fadebdr') { border-color: rgba(color, opacity) }
  if(!mode) { color }
  if(mode == 'fade') { rbga(color, fade) }
}
```

This mixin isn't really meant to be used by itself, it is used in conjunction with ``agency-theme()``. Its function is to make the other mixin DRY by setting the appropriate mode and corresponding styles.

## agency-theme(mode, opacity)

```css
agency-theme(mode = "bg", opacity = "100%") {
  .agency-hq &,
  .agency-hmpps &,
  .agency-jac &,
  .agency-ospt &,
  .agency-lc &,
  .agency-cica & {
    agency-color(mode, opacity, $primary)
  }
  .agency-hmcts & {
    agency-color(mode, opacity, $hmcts_primary)
  }
  .agency-laa & {
    agency-color(mode, opacity, $laa_primary)
  }
  .agency-pb & {
    agency-color(mode, opacity, $pb_primary)
  }
  .agency-opg & {
    agency-color(mode, opacity, $opg_primary)
  }
}
```

This mixin prevents having to add all the agency classes to every themeable element. 

You can use it with different modes which will do the following:

- no mode (default) returns just a pure colour to match 
- ``fade``: returns just a faded pure colour to match
- ``bg``: Change background colour to match, 
- ``fg``: change foreground colour to match, 
- ``bdr``: change border colour to match, 
- ``fadebg``: apply a faded background colour to match
- ``fadefg``: apply a faded foreground colour to match
- ``fadebdr``: apply a faded border colour to match

``agency-theme()`` can be used without a mode where you just want to get a colour and can be used with other mixins e.g. ``button(agency-theme())`` **NOTE**: This has not yet been tested as of 24/10/17

e.g.

``agency-theme('bg')`` will return the following:

```css
  .agency-hq &,
  .agency-hmpps &,
  .agency-jac &,
  .agency-ospt &,
  .agency-lc &,
  .agency-cica & {
	 background-color: $primary
  }
  .agency-hmcts & {
	 background-color: $hmcts_primary
  }
  .agency-laa & {
	 background-color: $laa_primary
  }
  .agency-pb & {
	 background-color: $pb_primary
  }
  .agency-opg & {
	 background-color: $opg_primary
  }
```

``agency-theme('bgfade', 20%)`` will return the following:

```css
  .agency-hq &,
  .agency-hmpps &,
  .agency-jac &,
  .agency-ospt &,
  .agency-lc &,
  .agency-cica & {
	 background-color: rgba($primary, 20%)
  }
  .agency-hmcts & {
	 background-color: rgba($hmcts_primary, 20%)
  }
  .agency-laa & {
	 background-color: rgba($laa_primary, 20%)
  }
  .agency-pb & {
	 background-color: rgba($pb_primary, 20%)
  }
  .agency-opg & {
	 background-color: rgba($opg_primary, 20%)
  }
```


## contrast(color)

```css
contrast(color) {
  background-color: color;
  if (dark(color)) {
    color: lighten(color, 40%)
  }
  if (light(color)) {
    color: darken(color, 40%)
  }
}
```

Uses the built in 'dark' and 'light' stylus mixins to determine if the background colour (specified as 'color') is lighter or darker than that colour and applies a contrasting shade of that colour as the foreground colour.

## use-icon(icon)

```css
use-icon(icon) {
  content: icon;
  font-family: 'moji-clarity';
  speak: none;
}
```

Can take an ascii value string to return an icon from the moji-clarity icon set from Icomoon. This must be used within a ``:before`` or ``:after`` selector.

The correct ascii values to use can be found in the 'icons.styl' stylesheet.

e.g.

``.el:before { use-icon("\f164") }`` will return the following:

```css
	.el:before {
	  content: "\f164";
	  font-family: 'moji-clarity';
	  speak: none;
	 }
```

