### `<form>`

`<form>` and `<\form>` represents the beginning and the end.

Everything inside form becomes a kind of text, option, selections or even like dialog box. <br /> 

#### `<input>`
e.g `<input type="[typename]" name="[name]" ... />`

*Typename*
<ul>
    <li>**text** (include value/placeholder)</li>
<\>

```
	<form>
	
		<input type="text" value="example" name="text1"/>
		<input type="text" placeholder="type here" name="text2"/>
		<input type="email" placeholder="type email here" name="email"/>
		<br />
		<br />
		
		<textarea name="textarea">textarea</textarea>
		
		<br />
		
		<select name="select">
			<option>Select Option...</option>
			<option>1</option>
			<option>2</option>
			<option>3</option>
		</select>
		
		<br />
		
		<input type="radio" name="color"/> Red
		<input type="radio" name="color"/> Green
		
		<br />
		
		<input type="checkbox" name="dog"/> Dog
		<input type="checkbox" name="cat"/> Cat
		<input type="checkbox" name="fish"/> Fish
		
		<br />
		
		<input type="submit" value="Click Me to Submit!" />
	</form>
```