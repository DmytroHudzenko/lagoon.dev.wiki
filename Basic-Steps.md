### Steps to integrate tests:
   - download prepared zip
    https://symfonycasts.com/screencast/symfony/setup
   - install grumPhp
    https://github.com/phpro/grumphp
   - install phpUnit
    https://symfony.com/doc/current/testing.html
   - install behat
    https://blog.rafalmuszynski.pl/how-to-configure-behat-with-symfony-4/
   - integrate coverage tool
    https://github.com/ibudasov/sleeper/blob/master/CoverageGateKeeper.php
   - integrate mutation testing
    https://blog.alejandrocelaya.com/2018/02/17/mutation-testing-with-infection-in-big-php-projects/

### Steps to integrate git (pull-requests and reviewers)

   - clone repo
   - create branch for the future work
   - make changes in the new branch and commit them
   - check if the project is still working
   - make pull-request
   - discuss your changes  in code review process with reviewer
   - accept the pull-request 

1.   investigate it: 
 https://rustycrate.ru/%D1%80%D1%83%D0%BA%D0%BE%D0%B2%D0%BE%D0%B4%D1%81%D1%82%D0%B2%D0%B0/2016/03/07/contributing.html

2.  '..., because...' in commit:
       https://medium.com/webdevops/because-in-commit-message-2a7a0eb52e7c

3.  investigate `git flow`

4.  investigate the quality of code: 
       https://habr.com/ru/company/oleg-bunin/blog/433326/

### Coding Style Guide
* Code MUST follow a “coding style guide” PSR [PSR-1].

* Code MUST use 4 spaces for indenting, not tabs.

* There MUST NOT be a hard limit on line length; the soft limit MUST be 120 characters; lines SHOULD be 80 characters or less.

* There MUST be one blank line after the namespace declaration, and there MUST be one blank line after the block of use declarations.

* Opening braces for classes MUST go on the next line, and closing braces MUST go on the next line after the body.

* Opening braces for methods MUST go on the next line, and closing braces MUST go on the next line after the body.

* Visibility MUST be declared on all properties and methods; abstract and final MUST be declared before the visibility; static MUST be declared after the visibility.

* Control structure keywords MUST have one space after them; method and function calls MUST NOT.

* Opening braces for control structures MUST go on the same line, and closing braces MUST go on the next line after the body.

* Opening parentheses for control structures MUST NOT have a space after them, and closing parentheses for control structures MUST NOT have a space before.
- Check more here: https://www.php-fig.org/psr/psr-2/