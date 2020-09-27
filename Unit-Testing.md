 By using " composer require phpunit/phpunit --div " command at the command window, download the PHP unit package. <br>
Then create " phpunit.xml " file with this code,<br><br>

<?xml version="1.0" encoding="UTF-8"?><br><br>

<phpunit bootstrap="vendor/autoload.php"<br>
        colors="true"<br>
        verbose="true"<br>
><br>
    <testsuits><br>
        <testsuits name="unit"><br>
            <directory>tests</directory><br>
        </testsuits><br>
    </testsuits><br>
</phpunit><br><br>

Finally, we check our PHPUnit...

![](https://github.com/Naeem1721/CSE327.6_Summer2020/blob/master/unit%20testing.PNG)


[Unit testing tutorial. ](https://www.youtube.com/watch?v=cRVkchE5kuE&list=PLe30vg_FG4OTsFRc1eWppZfYwZdMlLuhE&index=4&ab_channel=Bitfumes)