Test form:

```php
<?php

use Alpipego\AWP\Forms\Builders\FormBuilder;
use Alpipego\AWP\Forms\Elements\Inputs\EmailInterface;
use Alpipego\AWP\Forms\Elements\Inputs\Text;

$builder = new FormBuilder();
$form    = $builder->form()->setId('ding-dong')->setAutocomplete('off')->wrapElements('<p>%s</p>');
/** @var EmailInterface $mail */
$text          = $builder->addText();
$button        = $builder->addButton()->setValue('Button Click');
$checkbox      = $builder->addCheckbox()->setChecked();
$color         = $builder->addColor();
$date          = $builder->addDate()->setMin('2019-07-01')->setMax('2019-07-31')->setStep(7);
$dateTimeLocal = $builder->addDateTimeLocal()->setMin('2019-07-01T13:30')->setMax('2019-07-31T00:00')->setStep(3600);
$time          = $builder->addTime()->setMin('08:00')->setMax('20:00:00')->setStep(90);
$email         = $builder->addEmail()->addClass('test')->setRequired(true)->setMultiple(true);
$file          = $builder->addFile()->setAccept('image/*')->setCapture('environment');
$hidden        = $builder->addHidden()->setAutofocus();
$image         = $builder->addImage()->setAlt('alt')->setSrc('https://cdn.pixabay.com/photo/2013/07/12/17/47/test-pattern-152459_960_720.png')->setWidth(120)->setFormmethod('post')->setFormtarget('_blank');
$month         = $builder->addMonth();
$number        = $builder->addNumber()->setMin(0)->setMax(0.1)->setStep(0.001)->setPlaceholder('gimme a numba');
$password      = $builder->addPassword();
$radio1        = $builder->addRadio()->setName('radiso')->setValue('radio_1');
$radio2        = $builder->addRadio()->setName('radiso')->setValue('radio_2');
$fieldset      = $builder->addFieldset();
$fieldset->fieldset()->addClass('my-fieldset');
$fieldset->addRadio($radio1);
$radio3 = $fieldset->addRadio(clone $radio1)->setValue('radio_3');
$fieldset->addRadio()->setName('radio-groups')->setValue('radio_4');
$fieldset->addRadio()->setName('radio-groups')->setValue('radio_5');
$builder->addButton(new Text('text', new \Alpipego\AWP\Forms\Renderers\Input()));

$form->addClasses(['ima', 'post-form-class']);

echo $builder->render();
```