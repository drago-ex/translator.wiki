**How to begin**

Register extension.
```
extensions:
	- Drago\Localization\DI\TranslatorExtension(%appDir%/locale)
```

Put the trait into the presenter.
```php
use Drago\Localization\TranslatorAdapter
```

Call the translator with this method.
```php
$this->getTranslator();
```

**Creating translation files**

In the locale directory create en.ini with translation.

```ini
hello.world = Hello, world'!'
```

**Translation for templates**

The current language.
```php
{$this->lang}
```

Macro for translation in template.
```latte
{_'hello.world'}
```

**Translation for forms**
```php
$form->setTranslator($this->getTranslator());
$form->addText('hello', 'hello.world');
```

**Add custom path to translate file**

We will rewrite this method for the actual translation path.
```php
public function getTranslator(): Translator
{
	$translator = $this->translator;
	$translator->setCustomTranslate('/path/to/dir/' . $this->lang . '.ini');
	return $translator;
}
```

**Route for translation**
```php
$router->addRoute('[<lang=en cs|en>/]<presenter>/<action>', 'Presenter:action');
```

**Switching languages**
```latte
<a n:href="this, 'lang' => 'cs'">Czech</a>
<a n:href="this, 'lang' => 'en'">English</a>
```
