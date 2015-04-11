##Configuration

Severity can be configured for each check. It can be set to **"INFO"**, **"WARNING"**, or **"ERROR"**.

####Anonymous

Anonymous type structures check.

```haxe
var test:{a:Int, b:Int}; //AVOID
var test:TestType; //OK

typedef TestType = {
    var a:Int;
    var b:Int;
}
```

####ArrayInstantiation

Checks if the array is instantiated using [] and not with new.

```haxe
var arr1:Array<Int> = new Array<Int>(); //AVOID
var arr2:Array<Int> = []; //OK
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

Configurable by setting `character` property to `"tab"` or `"space"`.

####LineLength

Max line length (default 80)

Configurable by setting `maxCharacters` property.

####ListenerName

Checks that listener function names are prefixed with "on".

Listeners to check are configurable by setting `listeners` array property.

Default listeners are `addEventListener`, `addListener`, `on` and `once`.

```haxe
addEventListener("click", onClick); //OK
addEventListener("click", click); //AVOID
```

####MethodLength

Maximum function length (default 50 lines).

Configurable by setting `maxFunctionLines` property.

####Naming

Various checks on naming conventions.

Configurable by setting `privateUnderscorePrefix` property if you prefer not to use `_` prefix for private variables and functions.

####Override

Checks if override is not the starting access modifier.

```haxe
public override function test() {} //AVOID
override public function test() {} //OK
```

####PublicPrivate

Check for explicit use of private in classes and public in interfaces/externs.

In classes:
```haxe
private var _count:Int; //AVOID
var _count:Int; //OK

private function _test():Void {} //AVOID
function _test() {} //OK
```

In interfaces/externs:
```haxe
public var count:Int; //AVOID
var count:Int; //OK

public function test():Void {} //AVOID
function test() {} //OK
```

####Return

Warns if Void is used for return or if return type is not specified when returning.

```haxe
function test():Void {} //AVOID
function test() {} //OK

function test() {
    return;
} //AVOID
```

####Spacing

Spacing check on if statement and around operators.

Configurable by setting `spaceIfCondition`, `spaceAroundBinop`, `spaceAroundBinop` properties.

####TabForAligning

Checks if there are any tabs in the middle of a line.

####TODOComment

Checks if there are any TODO's left in the code.

####TrailingWhitespace

Checks if there are any trailing white spaces.

####Type

Checks if there are any class variables that doesn't have type.

```haxe
var _a = 1; //AVOID
var _a:Int = 1; //OK
```

####VariableInitialisation

Checks if the normal variables are initialised at class level.