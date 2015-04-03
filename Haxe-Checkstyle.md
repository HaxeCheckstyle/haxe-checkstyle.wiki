##Configuration

Severity can be configured for each check. It can be set to **"INFO"**, **"WARNING"**, or **"ERROR"**.

####ArrayInstantiation

Checks if the array is instantiated using [] and not with new.

```haxe
var arr1:Array = new Array(); //AVOID
var arr2:Array = []; //OK
```

####BlockFormat

Checks empty blocks and first/last lines of a block.

```haxe
function test() {} //OK

function test() {
} //AVOID

function test() { var a:Int = 1;
} //AVOID
```

####EmptyLines

Checks for consecutive empty lines (default 1).

Configurable by setting `maxConsecutiveEmptyLines` property.

####ERegInstantiation

Checks instantiation of regular expressions is in between ~/ and / and not with new.

```haxe
var regExp1:EReg = ~/[a-z]/; //OK
var regExp2:EReg = new EReg("haxe", "i"); //AVOID
```

####HexadecimalLiterals

Checks Hexadecimal literals.

```haxe
var clr1 = 0xffffff; //AVOID
var clr2 = 0xFFFFFF; //OK
```

####IndentationCharacter

Checks indentation character (tab or space, default is tab).

Configurable by setting `character` property to "tab" or "space".

####LineLength

Max line length (default 80)

Configurable by setting `maxCharacters` property.

####ListenerName

Checks listener function names.