# Introduction

PHP uses **namespaces** to organize code. Namespaces are like folders for types. You can nest namespaces by appending them one after another. The delimiter for a namespace is the backslash: `\`, so `MyClass` inside of the `MyNamespace` namespace would be identified as this: `MyNamespace\MyClass`. 

## Relative and Absolute Namespaces
Much like files on a unix-like filesystem, you can have *relative* or *absolute* namespaces. An absolute namespace always begins at the global namespace, `\`. You denote it with a leading backslash: `\Namespace\Class`.
This class is part of `Namespace`, which is exactly one level down from the global namespace. The naming convention for namespaces in PHP is `PascalCase`.

# Using Namespaces
To put a class inside of a namespace, you use the `namespace` keyword, like this:

```php
namespace Uomi;
class MyClass {}
```

Now this `MyClass` is part of the `Uomi` namespace.

Some rules:
- the `namespace` command should always be the first command in your .php file, after `<?php`.
- You can only have one `namespace` declaration per file.
- The `namespace` keyword is always absolute: your namespace will always be one level down from global.
- Because the `namespace` command is implicitly absolute, you cannot begin your namespace with `\` in a `namespace` declaration.

## Nesting Namespaces
Nesting is very simple, just append nested namespaces with a backslash:

```php
<?php
namespace Uomi\Model;
class ModelClass {}
```

## Referencing a Namespaced Class
Namespaces in PHP can be a little weird for some people. To reference `MyClass` from before, we have to qualify it as `Uomi\MyClass` if we are in the global namespace (the default) or as `\Uomi\MyClass` if we are in another namespace. See the example:

**File A**

```php
<?php
// namespace \Uomi; // this doesn't work
namespace Uomi;
class MyClass {}
```

**File B**

```php
<?php
// global namespace by default
// $myClass = new MyClass(); // this doesn't work
$myClass = new Uomi\MyClass(); // OK
$myClass = new \Uomi\MyClass(); // Also OK
```
## Referencing the Global Namespace from Within a Namespace
This one really trips people up. Global classes don't automatically work inside of a namespace, you have to fully qualify them with their namespace. For example, `stdClass` is the base for all classes in PHP, and it represents an empty object. But we have to say `\stdClass` inside of our namespaced code, otherwise PHP will look for `\Uomi\stdClass`, and not find it.
```php
<?php
namespace Uomi;
class MyClass {
    public $empty;
    function __construct() {
        // $this->empty = new stdClass(); // \Uomi\stdClass not found!
        $this->empty = new \stdClass(); // OK!
    }
}
```

## Saving time with the `use` keyword
`use` declarations tell PHP to alias `\OtherNamespace\ClassName` to `\YourNamespace\ClassName` so you can use them more quickly. If you look at a lot of the files in `/src/lib`, there's tons of `use` statements so we don't have to fully qualify common classes' namespaces every time we use them. Here's the previous code block using `use` declarations. Notice how they come after the `namespace` declaration and before any other code:
```php
<?php
namespace Uomi;

use \stdClass;

class MyClass {
    public $empty;
    function __construct() {
        $this->empty = new stdClass(); // OK!
        $this->empty = new \stdClass(); // Same difference!
    }
}
```
Unlike in `namespace` declarations, we *can* and often *should* use absolute namespace referencing in `use` statements (with the leading backslash).

Be sure to avoid collisions when using `use` declarations: don't alias a class in another namespace when it's name would conflict with something already in your namespace with the same name.

# Code Style
Whether you use `use` statements or fully qualify classes is a code style decision. Oftentimes with globally namespaced types and classes, it's fine to use full qualification, because it just means adding one character: `stdClass` vs `\stdClass`. 

With classes that have a long full qualification but are only used once in the file, it's usually not very valuable to write a `use` statement. For example, our model classes (like `\Uomi\Model\User`) extend `\Illuminate\Database\Eloquent\Model`, but the only time we reference that class is in the class declaration, so we just fully qualify it:

**src/lib/model/User.php**
```php
<?php
    namespace \Uomi\Model;
    class User extends \Illuminate\Database\Eloquent\Model { /* etc */ }
```

A counterexample is with Slim `Request` and `Response` objects. These are used by every route handler function in a controller, so we alias them:

**src/lib/controller/UserController.php**
```php
namespace \Uomi\Controller;

use \Slim\Http\Request;
use \Slim\Http\Response;
use \Slim\Container;

$this->group('/users', function() {
    $this->get('/{user_id}', '\Uomi\UserController:getUserHandler');
});

class UserController {
    /* ... */
    public function getUserHandler(Request $req, Response $res): Response { /* etc */ }
    /* ... */
}
```