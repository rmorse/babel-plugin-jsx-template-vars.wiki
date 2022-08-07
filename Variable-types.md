There are 3 types of variables that have different behaviours:

## 1. Replacement variables

Replacement variables are variables that will need to be replaced by a dynamic variable.

In Handlebars this would be: `{{name}}`, and if using PHP this would be: `<?php echo $data['name'] ?>`.

The default variable type is a replacement variable:

```js
Person.templateVars = [ 'name' ];
```

The type can also be passed as an argument:

```js
Person.templateVars = [ [ 'name', { type: 'replace' } ] ];
```

> **Note**
> Replacement variables generally work well and require no configuration.  But do watch out, replace variables will always be a string, so you might need to be careful to avoid `typeof` checks, and any other computations (using things like `parseInt()`) that are inherintly non "string" based.  You could do those things in a parent component first, and then in a child component, expose the variable using `.templateVars`.


## 2. Control variables (showing/hiding content)
Depending on the value of a specific variable, you might wish to show or hide content in your component.  Use the `control` type variable to signify this.

In the below example `show` is used as a control type variable.

```jsx
const Person = ( { name, favoriteColor, show } ) => {
    return (
        <>
            <h1>{ name }</h1>
            <p>Favorite color: { favoriteColor }</p>
            { show && <p>Show this content</p> }
        </>
    );
};
Person.templateVars = [ 'name', 'favoriteColor', [ 'show', { type: 'control' } ] ];
```
By signifying the variable as a control variable, the statement and expression is added to the output.

**If using Handlebars the output would be:**

```handlebars
<h1>{{name}}</h1>
<p>Favorite color: {{favoriteColor}}</p>
{{#if_truthy show}}
    <p>Show this content</p>
{{/if_truthy}}
```

**If you are using PHP the output would be:**
```php
<h1><?php echo $data['name']; ?></h1>
<p>Favorite color: <?php echo $data['favoriteColor']; ?></p>
<?php if ($data['show']) { ?>
    <p>Show this content</p>
<?php } ?>
```

> **Note:**
> The control variable and condition to evaluate is parsed from the source code automatically but **has significant limitations**.

### Current restrictions of control variables
 - Only detects conditions in a JSX expression container - e.g., in a components return function, or between opening and closing JSX tags `<>...</>`
 - JSX expressions must use `&&` to evaluate the condition and [show the JSX content as shown in the React JS docs](https://reactjs.org/docs/conditional-rendering.html).
 - Supports 4 types of expressions:
    1. `truthy` - if the value is truthy, show the content.
        ```jsx
        { isActive && <>...</> }
        ```
    2. `falsy` - if the value is falsy, show the content.
        ```jsx
        { ! isActive && <>...</> }
        ```
    3. `equals` - if the value is equal to the specified value, show the content.
        ```jsx
        { isActive === 'yes' && <>...</> }
        ```
    4. `not equals` - if the value is not equal to the specified value, show the content.
        ```jsx
        { isActive !== 'yes' && <>...</> }
        ```
 - **New**: the subject (or template var) can be on either side of the expression - e.g., `{ isActive === 'yes' && <>...</> }` or `{ 'yes' === isActive && <>...</> }`
 - **New**: supports combining multiple template vars in expressions - e.g., `{ isActive === anotherVar && <>...</> }`

_Support for more expression types is planned._


## 3. Lists (and repeatable elements)

To use repeatable elements and lists we have to use Handlebars tags, or a PHP `foreach` loop to iterate over the list items.

To achieve this, first we need to define which variable is array like - `favoriteColors` - and then the object properties of the child to be iterated (or no properties if the child is a JavaScript primitive).

```jsx
const Person = ( { name, favoriteColors } ) => {
    const favoriteColorsList = favoriteColors.map( ( color, index ) => {
        return (
            <p key={ index }>A favorite color: { color.label }</p>
        );
    } );
    return (
        <>
            <h1>{ name }</h1>
            { favoriteColorsList }
        </>
    );
};
// Setup favoriteColors as type list with objects as children.
Person.templateVars = [ 'name', [ 'favoriteColors', { type: 'list', child: { type: 'object', props: [ 'value', 'label' ] } } ] ];
```

**Generated handlebars code would look like this:**
```handlebars
<section class="profile">
    {{#favoriteColors}}
        <p>A favorite color: {{label}}</p>
    {{/favoriteColors}}
</section>
```
**Generated PHP code would look like this:**
```php
<section class="profile">
    <?php foreach ($data['favoriteColors'] as $item) { ?>
        <p>A favorite color: <?php echo $item['label']; ?></p>
    <?php } ?>
</section>
```

**Array mapping in JSX expressions is also supported:**
```jsx
const Person = ( { name, favoriteColors } ) => {
    return (
        <>
            <h1>{ name }</h1>
            { favoriteColors.map( ( color, index ) => {
                return (
                    <p key={ index }>A favorite color: { color.label }</p>
                );
            } ) }
        </>
    );
};
```

**As well as mapping flat arrays with JavaScript primitives:**
```jsx
const Person = ( { name, favoriteColors } ) => {
    return (
        <>
            <h1>{ name }</h1>
            { favoriteColors.map( ( color, index ) => {
                return (
                    <p key={ index }>A favorite color: { color }</p>
                );
            } ) }
        </>
    );
};
// Setup favoriteColors as type list with primitives.
Person.templateVars = [ 'name', [ 'favoriteColors', { type: 'list' } ] ];
```