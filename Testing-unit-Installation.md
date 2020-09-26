
Create a directory for PHP binaries; e.g., C:\bin<br>
Append ;C:\bin to PATH environment variable (related help)<br>
Download https://phar.phpunit.de/phpunit-6.5.phar and save the file as C:\bin\phpunit.phar<br>
Open a command line (e.g., press Windows+R » type cmd » ENTER)<br>
Create a wrapping batch script (results in C:\bin\phpunit.cmd):<br>
C:\Users\username> cd C:\bin<br>
C:\bin> echo @php "%~dp0phpunit.phar" %* > phpunit.cmd<br>
C:\bin> exit<br>
Open a new command line and confirm that can execute PHPUnit from any path:<br>
C:\Users\username> phpunit --version<br>

[Youtube link](https://www.youtube.com/watch?v=fYuVyQC-edQ&feature=youtu.be&ab_channel=KishorekumarreddyNerkundramgajendran)