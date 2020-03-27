# Sendinblue SMTP-Transactional Mailer 
You can send transactional mail with sendinblue easily using their SMTP API. I created this class to make my work easy.
You are free to use, modify according to your requirements. 

# How to use

Step 1. Download the class and include it in your project <br>
Step 2. Use the class as follow-

Example :
```php
<?php
use Wstory\Mail\Mail as myMailer;

require_once 'class.mail.php';

$email = new myMailer();
$email->from('sender@domain.com', 'Sender Name'); //Sender Name is optional
$email->subject('Confirmation Mail'); //Email Subject, required
$email->content('Hello, this is email content!'); //Your HTML content for the email body, required
$email->send('receiver@domain.com', 'Receiver Name'); //Receiver Name is not mandatory
?>
```

# Available methods



