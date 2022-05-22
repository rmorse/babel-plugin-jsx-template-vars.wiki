### JSX with `templateVars`:

```jsx
const Person = ( { name, dob, favoriteColors, favoriteArtists, traits, showColors = true, showArtists = true, ...props } ) => {
	const showTest = 'yes';
	const favoriteColorsList = favoriteColors.map( ( color, index ) => {
		return (
			<div key={ index }>
				{ color.label }
			</div>
		);
	} );
	return (
		<section class="profile">
			<h1>{ name }</h1>
			<p>Date of birth: { dob }</p>
			{ showColors && (
				<>
					<h2>Favorite Colors</h2>
					<div>{ favoriteColorsList }</div>
				</>
			) }
			{ showArtists && (
				<>
					<h2>Favorite Artists</h2>
					<div>
						{ favoriteArtists.map( ( artist, index ) => {
							return (
								<div key={ index }>
									{ artist.name } | { artist.genre }
								</div>
							)
						} ) }
					</div>
				</>
			) }
			<h2>Character traits</h2>
			{ traits.map( ( trait, index ) => {
				return (
					<div>A trait: { trait }</div>
				);
			} ) }
			<h2>Character traits raw</h2>
			{ traits }
			<h2>Combining control + replace variables</h2> 
			{ showTest === 'yes' && name }
			<h2>Combining control + list variables</h2> 
			{ showTest === 'yes' && traits }
		</section>
	);
}
Person.templateVars = [
	'name',
	'dob',
	[ 'showColors', { type: 'control' } ],
	[ 'showArtists', { type: 'control' } ],
	[ 'favoriteColors', { type: 'list', child: { type: 'object', props: [ 'value', 'label' ] } } ],
	[ 'favoriteArtists', { type: 'list', child: { type: 'object', props: [ 'name', 'genre' ] } } ],
	[ 'traits', { type: 'list' } ],
	[ 'showTest', { type: 'control' } ],
];
```

### Will produce the following Handlebars code:
```handlebars
<section class="profile">
    <h1>{{name}}</h1>
    <p>Date of birth: {{dob}}</p>
    {{#if_truthy showColors}}
        <h2>Favorite Colors</h2>
        <div>
            {{#favoriteColors}}
                <div>{{label}}</div>
            {{/favoriteColors}}
        </div>
    {{/if_truthy}}
    {{#if_truthy showArtists}}
        <h2>Favorite Artists</h2>
        <div>
            {{#favoriteArtists}}
                <div>{{name}} | {{genre}}</div>
            {{/favoriteArtists}}
        </div>
    {{/if_truthy}}
    <h2>Character traits</h2>
    {{#traits}}
        <div>A trait: {{.}}</div>
    {{/traits}}
    <h2>Character traits raw</h2>
    {{#traits}}
        {{.}}
    {{/traits}}
    <h2>Combining control + replace variables</h2>
    {{#if_equal showTest "yes"}}
        {{name}}
    {{/if_equal}}
    <h2>Combining control + list variables</h2>
    {{#if_equal showTest "yes"}}
        {{#traits}}
            {{.}}
        {{/traits}}
    {{/if_equal}}
</section>
```

### Or the following PHP code:
```php
<section class="profile">
	<h1><?php echo htmlspecialchars($data["name"], ENT_QUOTES); ?></h1>
	<p>Date of birth: <?php echo htmlspecialchars($data["dob"], ENT_QUOTES); ?></p>
	<?php if ($data["showColors"]) { ?>
		<h2>Favorite Colors</h2>
		<div>
			<?php foreach ($data["favoriteColors"] as $item) { ?>
				<div><?php echo htmlspecialchars($item["label"], ENT_QUOTES); ?></div>
			<?php } ?>
		</div>
	<?php } ?>
	<?php if ($data["showArtists"]) { ?>
		<h2>Favorite Artists</h2>
		<div>
			<?php foreach ($data["favoriteArtists"] as $item) { ?>
				<div>
					<?php echo htmlspecialchars($item["name"], ENT_QUOTES); ?> | <?php echo htmlspecialchars($item["genre"], ENT_QUOTES); ?>
				</div>
			<?php } ?>
		</div>
	<?php } ?>
	<h2>Character traits</h2>
	<?php foreach ($data["traits"] as $item) { ?>
		<div>A trait: <?php echo htmlspecialchars($item, ENT_QUOTES); ?></div>
	<?php } ?>
	<h2>Character traits raw</h2>
	<?php foreach ($data["traits"] as $item) { ?>
			<?php echo htmlspecialchars($item, ENT_QUOTES); ?>
	<?php } ?>
	<h2>Combining control + replace variables</h2>
	<?php if ($data["showTest"] === "yes") { ?>
		<?php echo htmlspecialchars($data["name"], ENT_QUOTES); ?>
	<?php } ?>
	<h2>Combining control + list variables</h2>
	<?php if ($data["showTest"] === "yes") { ?>
		<?php foreach ($data["traits"] as $item) { ?>
			<?php echo htmlspecialchars($item, ENT_QUOTES); ?>
		<?php } ?>
	<?php } ?>
</section>
```