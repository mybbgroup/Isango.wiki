You can use any of these three buttons set in your theme

{$isango_buttons} - Settings from Isango is used (ACP)
{$isango_input['min']} - Small size buttons with text
{$isango_input['max']} - Big size buttons with text
{$isango_input['pop']} - A select dropdown

You can use your own buttons for login/register via Isango. Here is an example (Yahoo), use this code in any template:

`<button title="Register/login via Yahoo account" onclick="location.href='member.php?action=login&gateway=yahoo';">Yahoo</button>`

Simple links / button styled links also work:

`<a class="button" href="member.php?action=login&gateway=yahoo" title="Register/login via Yahoo account">Yahoo</a>`