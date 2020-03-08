Partials are stored at `/site/template/partials`. Think of them as reusable blocks injected into your handlebars templates **before** they get compiled.

**/site/templates/partials/piece-of-cake.hbs**
```handlebars
Piece of {{ cake }}
```

**/site/templates/call-a-partial.hbs**
```handlebars
{{> @piece-of-cake this }}
```
> Note: `@` and `this` are used by the JS version of Handlebars in Fractal to denote a partial and forward the data. Both will be automatically removed on PHP compilation by this plugin.

**/content/pizza/call-a-partial.txt**
```markdown
Title: 🍕
```

**/site/controllers/call-a-partial.php**
```php
<?php
return function ($site, $page, $kirby) {
    return ['cake' => $page->title()]; // cake => 🍕
};
```

**localhost:80/pizza**
```html
Piece of 🍕
```

## Settings

| bnomei.handlebars.        | Default        | Description               |            
|---------------------------|----------------|---------------------------|
| dir-partials | `callback`  | returning `kirby()->roots()->templates().'/partials'` |