# SimpleGallery Wiki

## Customization

### App class

The app class is called `SimpleGallery`.

You can simply extend / customize it:

```php
class MySimpleGalleryClass extends SimpleGallery {
    /**
     * (non-PHPdoc)
     * @see SimpleGallery::getTempDirectory()
     */
    public function getTempDirectory() {
        return '/path/to/my/custom/temp/dir/';
    }
}
```

If you want to use that customized version, you have to set the name of the new class in

```php
$GLOBALS['conf']['app']['class'] = 'MySimpleGalleryClass';
```

variable or the according config value:

```json
{
    "app": {
        "class": "MySimpleGalleryClass"
    }
}
```

### PHP include file

Create a file called `sgInclude.php` and begin with the following skeleton:

```php
<?php

defined('SG_INDEX') or die();


// start coding here
```

For example you can customize the `SimpleGallery` app class there:

```php
<?php

class MySimpleGallery extends SimpleGallery {
    /**
     * (non-PHPdoc)
     * @see SimpleGallery::getTempDirectory()
     */
    public function getTempDirectory() {
        return '/path/to/my/custom/temp/dir/';
    }
}

```

