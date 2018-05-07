> include './vendor/autoload.php'

This is give by express union after the creation
account
> $eum = new \Eumm\Eumm("id", "key", "pwd");

> print $eum->getAccountBalance();

> var_dump($eum->getAccountDetails("237xxxxxxxxx")->getPlan());