## You are responsible for your code

This applies to any code you share with the Piwigo community: a plugin, a theme, a pull request or a patch.

You are free to use the tools you want, including AI assistants. But whatever the tool, you are the author and you are responsible for the result. You must be able to:

- explain what your code does and why you wrote it this way;
- fix it when it breaks;
- handle bug and security reports.

If you can't explain a part of your code, don't publish it yet. It works on your screen, but a security issue is not visible on the screen.

If you use an AI assistant, give it our [piwigo-skills](https://github.com/Piwigo/piwigo-skills): it will know the Piwigo conventions.

## Editor Settings

* <u>Tabs vs Spaces</u>: use spaces to indent. Do not use tabs.
* <u>Linefeeds</u>: Ensure that your editor is saving files in the UNIX format. This means LF, not CRLF.

## Naming Conventions

<u>Variable Names</u>: Variable names should be in all lowercase, with
words separated by an underscore, example:

`$current_user` is right, but `$currentuser` and `$currentUser` are not.

Names should be descriptive, but concise. We don't want huge sentences
as our variable names, but typing an extra couple of characters is
always better than wondering what exactly a certain variable is for.

<u>Loop Indices</u>: The only situation where a one-character variable
name is allowed is when it's the index for some looping construct. In
this case, the index of the outer loop should always be `$i`. If there's
a loop inside that loop, its index should be `$j`, followed by `$k`, and
so on. If the loop is being indexed by some already-existing variable
with a meaningful name, this guideline does not apply, example:

``` php
for ($i = 0; $i < $outer_size; $i++)
{
  for ($j = 0; $j < $inner_size; $j++)
  {
    foo($i, $j);
  }
}
```

<u>Function Names</u>: Functions should also be named descriptively.
We're not programming in C here, we don't want to write functions called
things like "stristr()". Again, all lower-case names with words
separated by a single underscore character. Function names should
preferably have a verb in them somewhere. Good function names are
print_login_status(), get_user_data(), etc.

<u>Function Arguments</u>: Arguments are subject to the same guidelines
as variable names. We don't want a bunch of functions like: do_stuff($a,
$b, $c). In most cases, we'd like to be able to tell how to use a
function by just looking at its declaration.

<u>Summary</u>: The basic philosophy here is to not hurt code clarity
for the sake of laziness. This has to be balanced by a little bit of
common sense, though; print_login_status_for_a_given_user() goes too
far, for example -- that function would be better named
print_user_login_status() , or just print_login_status().

## Code Layout

<u>Standard header for new files</u>: Here is a template of the header
that must be included at the start of all PhpWebGallery files:

``` php
<?php
// +-----------------------------------------------------------------------+
// | This file is part of Piwigo.                                          |
// |                                                                       |
// | For copyright and license information, please view the COPYING.txt    |
// | file that was distributed with this source code.                      |
// +-----------------------------------------------------------------------+
```

<u>Always include the braces</u>: This is another case of being too lazy
to type 2 extra characters causing problems with code clarity. Just
don't, examples:

``` php
if (condition) do_stuff(); // wrong

if (condition) // wrong
  do_stuff();

if (condition) // right
{
  do_stuff();
}

while (condition) // wrong
  do_stuff();

while (condition) // right
{
  do_stuff();
}

for ($i = 0; $i < size; $i++) // wrong
  do_stuff($i);

for ($i = 0; $i < size; $i++) // right
{
  do_stuff();
}
```

<u>One line test</u>: do not use a one line "if" statement, always use a next line.

``` php
if (condition) { do_stuff(); } // wrong

if (condition) // right
{
  do_stuff();
}
```

<u>Where to put the braces</u>: Braces always go on their own line. The
closing brace should also always be at the same column as the
corresponding opening brace, examples:

``` php
if (condition)
{
  while (condition2)
  {
    ...
  }
}
else 
{
  ...
}
```

<u>Use spaces between tokens</u>: This is another simple, easy step that
helps keep code readable without much effort. Whenever you write an
assignment, expression, etc.. Always leave one space between the tokens.
Basically, write code as if it was English. Put spaces between variable
names and operators. Don't put spaces just after an opening bracket or
before a closing bracket (many occurences must be modified in actual
code, 2004-06-19). Don't put spaces just before a comma or a semicolon.
This is best shown with a few examples, examples:

``` php
$i=0; // wrong
$i = 0; // right
                
if($i<7) ...  // wrong
if ($i < 7) ... // right
                
if ( ($i < 7)&&($j > 8) ) ...  // wrong
if (($i < 7) and ($j > 8)) ... // right
                
do_stuff( $i, "foo", $b ); // wrong
do_stuff($i, "foo", $b); // right
                
for($i=0; $i<$size; $i++) ... // wrong
for($i = 0; $i < $size; $i++) ... // right
```

<u>Operator precedence</u>: Do you know the exact precedence of all the
operators in PHP? Neither do I. Don't guess. Always make it obvious by
using brackets to force the precedence of an equation so you know what
it does, examples:

``` php
/* what's the result? who knows. */

$bool = ($i < 7 and $j > 8 or $k == 4);

/* now you can be certain what I'm doing here. */

$bool = (($i < 7) and (($j < 8) or ($k == 4)))
```

<u>SQL code layout</u>: An SQL query always starts with a line break and
the SQL code has its own indentation, so **don't mix with PHP indentation**.
Here's a sample of how SQL code should look. Note where the lines break,
the capitalization, examples:

``` php
if ($variable <= 0)
{
  if (0 == $variable)
  {
    $query = '
SELECT
    file,
    tn_ext,
    date_available,
    storage_category_id
  FROM '.IMAGES_TABLE.'
    JOIN '.IMAGE_CATEGORY_TABLE.' ON id = image_id
  WHERE storage_category_id IS NOT NULL
    AND date_available = \''.$calendar_day.'\'
  ORDER BY RAND()
  LIMIT 0,1
;';
  }
}
```

## General Guidelines

<u>line length</u>: code lines (except in templates) must not exceed 120 (previously 80, but we're in 2023 now) characters. Please respect this simple convention.

<u>operators (&&,and,\|\|,or)</u>: always use "and" and "or" instead of "&&" and "\|\|".

<u>boolean conditions</u>: since it changes in every programming language, do not test integer variable like if ($int_var). Always make test returning boolean values :

``` php
/* Wrong */
$test = 0; // wrong
if ( $test ) ...

/* Right */
if (0 == $test)...

$test = true;
if ( $test ) ...
```

<u>Quoting strings</u>: There are two different ways to quote strings in
PHP - either with single quotes or with double quotes. The main
difference is that the parser does variable interpolation in
double-quoted strings, but not in single quoted strings. Because of
this, you should always use single quotes unless you specifically need
variable interpolation to be done on that string. This way, we can save
the parser the trouble of parsing a bunch of strings where no
interpolation needs to be done.

Also, if you are using a string variable as part of a function call, you
do not need to enclose that variable in quotes. Again, this will just
make unnecessary work for the parser. Note, however, that nearly all of
the escape sequences that exist for double-quoted strings will not work
with single-quoted strings. Be careful, and feel free to break this
guideline if it's making your code harder to read, examples:

``` php
/* wrong */

$str = "This is a really long string with no variables
for the parser to find.";

do_stuff("$str");

/* right */

$str = 'This is a really long string with no variables
for the parser to find.';

do_stuff($str);
```

<u>Associative array keys</u>: In PHP, it's legal to use a literal
string as a key to an associative array without quoting that string. We
don't want to do this -- the string should always be quoted to avoid
confusion. Note that this is only when we're using a literal, not when
we're using a variable, examples:

``` php
/* wrong */

$foo = $assoc_array[blah];

/* right */

$foo = $assoc_array['blah'];
```

<u>Comments</u>: Each function should be preceded by a comment that
tells a programmer everything they need to know to use that function.
The meaning of every parameter, the expected input, and the output are
required as a minimal comment. The function's behaviour in error
conditions (and what those error conditions are) should also be present.
Nobody should have to look at the actual source of a function in order
to be able to call it with confidence in their own code.

In addition, commenting any tricky, obscure, or otherwise
not-immediately-obvious code is clearly something we should be doing.
Especially important to document are any assumptions your code makes, or
preconditions for its proper operation. Any one of the developers should
be able to look at any part of the application and figure out what's
going on in a reasonable amount of time.

I'd like to use phpdocumentor to generate documentation, here is an
example of good function comment :

``` php
/**
 * Is the category accessible to the connected user ?
 *
 * Note : if the user is not authorized to see this category, page creation
 * ends (exit command in this function)
 *
 * @param int category id to verify
 * @return void
 */
function check_restrictions( $category_id )
{...
```

<u>Magic numbers</u>: Don't use them. Use named constants for any
literal value other than obvious special cases. Basically, it's OK to
check if an array has 0 elements by using the literal 0. It's not OK to
assign some special meaning to a number and then use it everywhere as a
literal. This hurts readability AND maintainability. Included in this
guideline is that we should be using the constants TRUE and FALSE in
place of the literals 1 and 0 -- even though they have the same values,
it's more obvious what the actual logic is when you use the named
constants.

<u>Inline conditionals</u>: Inline conditionals should only be used to
do very simple things. Preferably, they will only be used to do
assignments, and not for function calls or anything complex at all. They
can be harmful to readability if used incorrectly, so don't fall in love
with saving typing by using them, examples:

``` php
/* Bad place to use them */

(($i < $size) && ($j > $size)) ? do_stuff($foo) : do_stuff($bar);

/* OK place to use them */

$min = ($i < $j) ? $i : $j;
```

<u>Don't use uninitialized variables</u>: Since PhpWebGallery 1.3, we
intend to use a higher level of run-time error reporting. This will mean
that the use of an uninitialized variable will be reported as an error.
This will come up most often when checking which HTML form variables
were passed. These errors can be avoided by using the built-in isset()
function to check whether a variable has been set, examples:

``` php
/* Old way */

if ($forum) ...

/* New way */

if (isset($forum)) ...
```

<u>Don't use PHP short tags</u>: Many shared hosts set short_open_tag=0,
as a consequence short hand openning tags will cause parsing error.

``` php
/* Bad */
<? /* code */ ?>
<?= $var ?>

/* Good */
<?php /* code */ ?>
<?php echo $var; ?>
```

<u>Don't use array_push()</u>: array_push is 50% slower than the
brackets operator.

``` php
/* Bad */
array_push($table, $row);

/* Good */
$table[] = $row;
```

array_push is still slower for multiple insertions.