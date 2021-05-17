## Ejecución de test en versión 3.3.0

## Total Test: 24, Positivos: 22, Negativos: 4, Tiempo: 134 segundos.


| Grupo           | Nombre Test| Resultado| Comentario|
| ------------ | --------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ | ------- |
| Create and Publish page | Should create a page and publish it!| failed| TEST BODY 1 visit http://localhost:2368/ghost/#/signin 2 get input[name="identification"] (xhr) GET 403 /ghost/api/v3/admin/users/me/?include=roles (xhr) GET 200 /ghost/api/v3/admin/site/ (xhr) GET 200 /ghost/api/v3/admin/authentication/setup/3type w.martinezq@uniandes.edu.co 4 get input[name="password"] 5 type AbcDefgHi#2021 6 get button.login 7 click (xhr) POST 201 /ghost/api/v3/admin/session 8 visit http://localhost:2368/ghost/#/pages (xhr) GET 200 ghost/api/v3/admin/authentication/setup/ 9 get .gh-editor-title.ember-text-area.gh-input.ember-view 0 (new url) http://localhost:2368/ghost/#/signin (xhr) GET 200 /ghost/api/v3/admin/config/ (xhr) GET 200 /ghost/api/v3/admin/settings/?type=blog,theme,private,members,bulk_email (xhr) GET 200 ghost/api/v3/admin/users/me/?include=roles (xhr) GET 200 /changelog.json (xhr) GET 200 /ghost/api/v3/admin/notifications/ (xhr) GET 200 ghost/api/v3/admin/pages/?limit=30&page=1&filter=status [draft,scheduled,published] (xhr) GET 200 /ghost/api/v3/admin/tags/?limit=all (xhr) GET 200 /ghost/api/v3/admin/users/?limit=all&include=roles (new url) http://localhost:2368/ghost/#/pages AssertionError Timed out retrying after 4000ms: Expected to find element: .gh-editor-title.ember-text-area.gh-input.ember-view, but never found it. cypress/support/page-objects/publish-page.js:10:19    8      9      getPageTittle() { > 10          return cy.get('.gh-editor-title.ember-text-area.gh-input.ember-view'); ^ 11      }   12    13     getPanelPage() {  View stack trace  Print to console|
| Delete page | Should delete a page!| failed|TEST BODY 1 visit http://localhost:2368/ghost/#/signin 2 get input[name="identification"] (xhr) GET 403 /ghost/api/v3/admin/users/me/?include=roles (xhr) GET 200 /ghost/api/v3/admin/site/ (xhr) GET 200 /ghost/api/v3/admin/authentication/setup/ 3 type w.martinezq@uniandes.edu.co 4 get input[name="password"] 5 type AbcDefgHi#2021 6 get button.login 7 click (xhr) POST 201 /ghost/api/v3/admin/session 8
visit http://localhost:2368/ghost/#/pages (xhr) GET 200 /ghost/api/v3/admin/authentication/setup/ 9 get .gh-content-entry-title 0 (new url) 
ttp://localhost:2368/ghost/#/signin (xhr) GET 200 /ghost/api/v3/admin/config/ (xhr) GET 200 /ghost/api/v3/admin/settings/? ype=blog,theme,private,members,bulk_email (xhr) GET 200 /ghost/api/v3/admin/users/me/?include=roles (xhr) GET 200 /changelog.json (xhr) GET 200 /ghost/api/v3/admin/notifications/ (xhr) GET 200 /ghost/api/v3/admin/pages/?limit=30&page=1&filter=status:[draft,scheduled,published] (xhr) GET 200 /ghost/api/v3/admin/tags/?limit=all (xhr) GET 200 /ghost/api/v3/admin/users/?limit=all&include=roles (new url) http://localhost:2368/ghost/#/pages AssertionError Timed out retrying after 4000ms: Expected to find element: .gh-content-entry-title, but never found it. cypress/support/page- bjects/delete-page.js:7:19 5  6      getMiniPageTittle() { >  7         return cy.get('.gh-content-entry-title'); ^   8      } 9 10    getPostSettings() { View stack trace Print to console |
| UnPublishPage  | Should delete a page!| failed|TEST BODY 1 visit http://localhost:2368/ghost/#/signin 2 get input[name="identification"] (xhr) GET 403 /ghost/api/v3/admin/users/me/?include=roles (xhr) GET 200 /ghost/api/v3/admin/site/ (xhr) GET 200 /ghost/api/v3/admin/authentication/setup/ 3 type w.martinezq@uniandes.edu.co 4 get input[name="password"] 5 type AbcDefgHi#2021 6 get button.login 7 click (xhr) POST 201 /ghost/api/v3/admin/session 8 visit http://localhost:2368/ghost/#/pages (xhr) GET 200 /ghost/api/v3/admin/authentication/setup/ 9 get .gh-content-entry-title 0 (new url) http://localhost:2368/ghost/#/signin (xhr) GET 200 /ghost/api/v3/admin/config/ (xhr) GET 200 /ghost/api/v3/admin/settings/ type=blog,theme,private,members,bulk_email (xhr) GET 200 /ghost/api/v3/admin/users/me/?include=roles (xhr) GET 200 /changelog.json (xhr) GET 200 /ghost/api/v3/admin/notifications/ (xhr) GET 200 /ghost/api/v3/admin/pages/?limit=30&page=1&filter=status:[draft,scheduled,published] (xhr) GET 200 /ghost/api/v3/admin/tags/?limit=all (xhr) GET 200 /ghost/api/v3/admin/users/?limit=all&include=roles (new url) http://localhost:2368/ghost/#/pages AssertionError Timed out retrying after 4000ms: Expected to find element: .gh-content-entry-title, but never found it. cypress/support/page-objects/unpublish-page.js:6:19 4  5 getMiniPageTittle() { > 6  return cy.get('.gh-content-entry-title');^ 7 } 8  9 getUnPublishSelector() {  View stack trace Print to console |
| Gestion de post  | Deberia publicar el post de manera correcta|failed|BEFORE ALL 1 visit http://localhost:2368/ghost/#/signin 2 get input[name="identification"] (xhr) GET 403 /ghost/api/v3/admin/users/me/?include=roles (xhr) GET 200 /ghost/api/v3/admin/site/ (xhr) GET 200 /ghost/api/v3/admin/authentication/setup/ 3 type w.martinezq@uniandes.edu.co 4 get input[name="password"] 5 type AbcDefgHi#2021 6 get button.login 7 click (xhr) POST 201 /ghost/api/v3/admin/session TEST BODY 1 visit http://localhost:2368/ghost/#/signin 2 get input[name="identification"] 3 type w.martinezq@uniandes.edu.co (xhr) GET 200 /ghost/api/v3/admin/config/ (xhr) GET 200 /ghost/api/v3/admin/settings/ type=blog,theme,private,members,bulk_email (xhr) GET 200 /ghost/api/v3/admin/users/me/?include=roles (xhr) GET 200 /changelog.json (xhr) GET 200 /ghost/api/v3/admin/notifications/ (new url) http://localhost:2368/ghost/#/site 4 get input[name="password"] 0 AssertionError Timed out retrying after 4000ms: Expected to find element: input[name="password"], but never found it. cypress/support/page-objects/login-page.js:15:15 13 14   getPasswordInput() { > 15      return cy.get(this.txtPassword);  ^ 16 } 17 18 getLoginButton() { View stack trace Print to console|
| Staff Invitation  | If email field is null invite people|passed||
| Staff Invitation  | Should invite people|passed||
| Staff Invitation  | Should resend invitation|passed||
| Staff Invitation  | If email user is registered invite people|passed||
| Staff User  | Staff user account change name null|passed||
| Staff User  | user account change name|passed||
| Staff User  | user account website|passed||
| Staff User  | user account change bio|passed||
| Authentication Management  | Should show an error message whether user and password are wrong|passed||
| Authentication Management  | Should show an error message whether the user is empty|passed||
| Authentication Management  |Should show an error message whether the user and password are empty|passed||
| Authentication Management  |Should display an error message whether the user clicks on Forgot My Password btn, without email|passed||
| Authentication Management  |Should login with right user and password|passed||
| Authentication Management  |Should block the user to go to /site page if session is no longer active|passed||
| Password Management  |Should show an error in both, Old password and New password inputs, when those values are empty|passed||
| Password Management  |Should show an error whether the new password and old password doesnt match|passed||
| Password Management  |Should show an error whether the new password contains less than 10 characters|passed||
| Password Management  |Should show an error whether the new password is insecure|passed||
| Password Management  |Should show update the password|passed||
| Password Management  |should not be able to login with old password|passed||



## Ejecución de test en versión 3.4

## Total Test: 26, Positivos: 14, Negativos: 12, Tiempo: 123 segundos.


| Grupo           | Nombre Test| Resultado| Comentario|
| ------------ | --------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ | ------- |



Create and Publish page
Should create a page and publish it!failed
TEST BODY
1
visit
http://localhost:2370/ghost/#/signin
2
get
input[name="identification"]
(xhr)
GET 403 /ghost/api/v3/admin/users/me/?include=roles
(xhr)
GET 200 /ghost/api/v3/admin/site/
(xhr)
GET 200 /ghost/api/v3/admin/authentication/setup/
3
type
w.martinezq@uniandes.edu.co
4
get
input[name="password"]
5
type
AbcDefgHi#2021
6
get
button.login
7
click
(xhr)
POST 201 /ghost/api/v3/admin/session
8
visit
http://localhost:2368/ghost/#/pages
CypressError
cy.visit() failed because you are attempting to visit a URL that is of a different origin.

The new URL is considered a different origin because the following parts of the URL are different:

  > port

You may only cy.visit() same-origin URLs within a single test.

The previous URL you visited was:

  > 'http://localhost:2370'

You're attempting to visit this URL:

  > 'http://localhost:2368'

You may need to restructure some of your test code to avoid this problem.Learn more
cypress/integration/ghost/pages/pages-create-spec.js:17:12
  15 |         // Given a user autenticated 
  16 |         cy.login(null, null, true);
> 17 |         cy.visit('http://localhost:2368/ghost/#/pages');
     |            ^
  18 | 
  19 |         // When a user creates a page 
  20 |         //publishPage.getPageMenu().click(); 
View stack trace
 Print to console
Delete page
Should delete a page!failed
TEST BODY
1
visit
http://localhost:2370/ghost/#/signin
(xhr)
GET (canceled) /ghost/api/v3/admin/config/
(xhr)
GET (canceled) /ghost/api/v3/admin/settings/?group=site,theme,private,members,portal,newsletter,email,amp,labs,slack,unsplash,views,firstpromoter
(xhr)
GET (canceled) /ghost/api/v3/admin/users/me/?include=roles
2
get
input[name="identification"]
0
(xhr)
GET 200 /ghost/api/v3/admin/users/me/?include=roles
(xhr)
GET 200 /ghost/api/v3/admin/site/
(xhr)
GET 200 /ghost/api/v3/admin/config/
(xhr)
GET 200 /ghost/api/v3/admin/settings/?group=site,theme,private,members,portal,newsletter,email,amp,labs,slack,unsplash,views,firstpromoter
(xhr)
GET 200 /ghost/api/v3/admin/notifications/
(xhr)
GET (canceled) /changelog.json
(xhr)
GET 200 /ghost/api/v3/admin/authentication/setup/
(page load)
--page loaded--
(new url)
http://localhost:2370/#/site
AssertionError
Timed out retrying after 4000ms: Expected to find element: input[name="identification"], but never found it.
cypress/support/page-objects/login-page.js:11:15
   9 | 
  10 |   getUserInput() {
> 11 |     return cy.get(this.txtUser);
     |               ^
  12 |   }
  13 | 
  14 |   getPasswordInput() { 
View stack trace
 Print to console
UnPublishPage page
Should delete a page!failed
TEST BODY
1
visit
http://localhost:2370/ghost/#/signin
2
get
input[name="identification"]
(xhr)
GET 403 /ghost/api/v3/admin/users/me/?include=roles
(xhr)
GET 200 /ghost/api/v3/admin/site/
(xhr)
GET 200 /ghost/api/v3/admin/authentication/setup/
3
type
w.martinezq@uniandes.edu.co
4
get
input[name="password"]
5
type
AbcDefgHi#2021
6
get
button.login
7
click
(xhr)
POST --- /ghost/api/v3/admin/session
8
visit
http://localhost:2368/ghost/#/pages
CypressError
cy.visit() failed because you are attempting to visit a URL that is of a different origin.

The new URL is considered a different origin because the following parts of the URL are different:

  > port

You may only cy.visit() same-origin URLs within a single test.

The previous URL you visited was:

  > 'http://localhost:2370'

You're attempting to visit this URL:

  > 'http://localhost:2368'

You may need to restructure some of your test code to avoid this problem.Learn more
cypress/integration/ghost/pages/pages-unpublish-spec.js:17:12
  15 |         // Given a user autenticated 
  16 |         cy.login(null, null, true);
> 17 |         cy.visit('http://localhost:2368/ghost/#/pages');
     |            ^
  18 | 
  19 |         unPublishPage.getMiniPageTittle().click();
  20 |  
View stack trace
 Print to console
Gestion de post
Deberia publicar el post de manera correcta
Crear el post con el titulofailed
BEFORE ALL
1
visit
http://localhost:2370/ghost/#/signin
2
get
input[name="identification"]
(xhr)
GET 403 /ghost/api/v3/admin/users/me/?include=roles
(xhr)
GET 200 /ghost/api/v3/admin/site/
(xhr)
GET 200 /ghost/api/v3/admin/authentication/setup/
3
type
w.martinezq@uniandes.edu.co
4
get
input[name="password"]
5
type
AbcDefgHi#2021
6
get
button.login
7
click
(xhr)
POST 201 /ghost/api/v3/admin/session
TEST BODY
1
visit
http://localhost:2370/ghost/#/signin
2
get
input[name="identification"]
3
type
w.martinezq@uniandes.edu.co
(xhr)
GET 200 /ghost/api/v3/admin/config/
(xhr)
GET 200 /ghost/api/v3/admin/settings/?group=site,theme,private,members,portal,newsletter,email,amp,labs,slack,unsplash,views,firstpromoter
(xhr)
GET 200 /ghost/api/v3/admin/users/me/?include=roles
(xhr)
GET 200 /changelog.json
(xhr)
GET 200 /ghost/api/v3/admin/notifications/
(new url)
http://localhost:2370/ghost/#/site
4
get
input[name="password"]
0
AssertionError
Timed out retrying after 4000ms: Expected to find element: input[name="password"], but never found it.
cypress/support/page-objects/login-page.js:15:15
  13 | 
  14 |   getPasswordInput() {
> 15 |     return cy.get(this.txtPassword);
     |               ^
  16 |   }
  17 |   
  18 |   getLoginButton() { 
View stack trace
 Print to console
Staff Invitation
If email field is null invite peoplepassed
Should invite peoplepassed
Should resend invitationpassed
If email user is registered invite peoplepassed
Staff User
Staff user account change name nullpassed
Staff user account change namepassed
Staff user account websitepassed
Staff user account change biopassed
Authentication Management
Should show an error message whether user and password are wrongpassed
Should show an error message whether the user is emptypassed
Should show an error message whether the password is emptypassed
Should show an error message whether the user and password are emptypassed
Should display an error message whether the user clicks on Forgot My Password btn, without emailpassed
Should login with right user and passwordpassed
Should block the user to go to /site page if session is no longer activefailed
TEST BODY
(xhr)
GET 200 /ghost/api/v3/admin/site/
1
visit
http://localhost:2370/ghost/#/signin
(xhr)
GET (canceled) /ghost/api/v3/admin/authentication/setup/
2
get
input[name="identification"]
(xhr)
GET 403 /ghost/api/v3/admin/users/me/?include=roles
(xhr)
GET 200 /ghost/api/v3/admin/site/
(xhr)
GET 200 /ghost/api/v3/admin/authentication/setup/
3
type
w.martinezq@uniandes.edu.co
4
get
input[name="password"]
5
type
AbcDefgHi#2021
6
get
button.login
7
click
(xhr)
POST 201 /ghost/api/v3/admin/session
8
clearCookies
9
visit
http://localhost:2370/ghost/#/signin
10
reload
(xhr)
GET (canceled) /ghost/api/v3/admin/config/
(xhr)
GET (canceled) /ghost/api/v3/admin/settings/?group=site,theme,private,members,portal,newsletter,email,amp,labs,slack,unsplash,views,firstpromoter
(xhr)
GET (canceled) /ghost/api/v3/admin/users/me/?include=roles
11
url
12
assert
expected http://localhost:2370/ghost/#/signin to include #/signin
13
wait
2000
(xhr)
GET 200 /ghost/api/v3/admin/users/me/?include=roles
(xhr)
GET 200 /ghost/api/v3/admin/site/
(xhr)
GET 200 /ghost/api/v3/admin/config/
(xhr)
GET 200 /ghost/api/v3/admin/settings/?group=site,theme,private,members,portal,newsletter,email,amp,labs,slack,unsplash,views,firstpromoter
(xhr)
GET 200 /ghost/api/v3/admin/notifications/
(xhr)
GET (canceled) /changelog.json
(xhr)
GET 200 /ghost/api/v3/admin/authentication/setup/
(page load)
--page loaded--
(new url)
http://localhost:2370/#/site
14
visit
http://localhost:2370/ghost/#/site
15
url
16
assert
expected http://localhost:2370/ghost/#/site to include #/signin
(xhr)
GET 200 /ghost/api/v3/admin/users/me/?include=roles
(xhr)
GET 200 /ghost/api/v3/admin/site/
(xhr)
GET 200 /ghost/api/v3/admin/config/
(xhr)
GET 200 /ghost/api/v3/admin/settings/?group=site,theme,private,members,portal,newsletter,email,amp,labs,slack,unsplash,views,firstpromoter
(xhr)
GET 200 /ghost/api/v3/admin/notifications/
(xhr)
GET 200 /changelog.json
AssertionError
Timed out retrying after 4000ms: expected 'http://localhost:2370/ghost/#/site' to include '#/signin'
cypress/integration/ghost/user-management/authentication-spec.js:111:16
  109 |       
  110 |       // Then the app must be /signin as a redirection of the system
> 111 |       cy.url().should('include', '#/signin');
      |                ^
  112 |     });
  113 | 
  114 |   }); 
View stack trace
 Print to console
Password Management :: Handle errors
Should show an error in both, Old password and New password inputs, when those values are emptyfailed
BEFORE ALL
1
clearCookies
2
visit
http://localhost:2370/ghost/#/signin
3
reload
(xhr)
GET (canceled) /ghost/api/v3/admin/users/me/?include=roles
(xhr)
GET 403 /ghost/api/v3/admin/users/me/?include=roles
TEST BODY
1
visit
http://localhost:2370/ghost/#/signin
2
get
input[name="identification"]
(xhr)
GET 200 /ghost/api/v3/admin/site/
(xhr)
GET 200 /ghost/api/v3/admin/authentication/setup/
3
type
w.martinezq@uniandes.edu.co
4
get
input[name="password"]
5
type
AbcDefgHi#2021
6
get
button.login
7
click
(xhr)
POST 201 /ghost/api/v3/admin/session
8
wait
1000
(xhr)
GET 200 /ghost/api/v3/admin/config/
(xhr)
GET 200 /ghost/api/v3/admin/settings/?group=site,theme,private,members,portal,newsletter,email,amp,labs,slack,unsplash,views,firstpromoter
(xhr)
GET 200 /ghost/api/v3/admin/users/me/?include=roles
(xhr)
GET 200 /changelog.json
(xhr)
GET 200 /ghost/api/v3/admin/notifications/
(new url)
http://localhost:2370/ghost/#/site
9
get
div.gh-nav-bottom div[role="button"]
10
click
(uncaught exception)
TypeError: n.includes is not a function
TypeError
The following error originated from your application code, not from Cypress. It was caused by an unhandled promise rejection.

  > n.includes is not a function

When Cypress detects uncaught errors originating from your application it will automatically fail the current test.

This behavior is configurable, and you can choose to turn this off by listening to the uncaught:exception event.Learn more
View stack trace
 Print to console
Should show an error whether the new password and old password doesnt matchfailed
TEST BODY
1
visit
http://localhost:2370/ghost/#/signin
2
get
input[name="identification"]
(xhr)
GET 403 /ghost/api/v3/admin/users/me/?include=roles
(xhr)
GET 200 /ghost/api/v3/admin/site/
(xhr)
GET 200 /ghost/api/v3/admin/authentication/setup/
3
type
w.martinezq@uniandes.edu.co
4
get
input[name="password"]
5
type
AbcDefgHi#2021
6
get
button.login
7
click
(xhr)
POST 201 /ghost/api/v3/admin/session
8
wait
1000
(xhr)
GET 200 /ghost/api/v3/admin/config/
(xhr)
GET 200 /ghost/api/v3/admin/settings/?group=site,theme,private,members,portal,newsletter,email,amp,labs,slack,unsplash,views,firstpromoter
(xhr)
GET 200 /ghost/api/v3/admin/users/me/?include=roles
(xhr)
GET 200 /changelog.json
(xhr)
GET 200 /ghost/api/v3/admin/notifications/
(new url)
http://localhost:2370/ghost/#/site
9
get
div.gh-nav-bottom div[role="button"]
10
click
(uncaught exception)
TypeError: n.includes is not a function
TypeError
The following error originated from your application code, not from Cypress. It was caused by an unhandled promise rejection.

  > n.includes is not a function

When Cypress detects uncaught errors originating from your application it will automatically fail the current test.

This behavior is configurable, and you can choose to turn this off by listening to the uncaught:exception event.Learn more
View stack trace
 Print to console
Should show an error whether the new password contains less than 10 charactersfailed
TEST BODY
1
visit
http://localhost:2370/ghost/#/signin
2
get
input[name="identification"]
(xhr)
GET 403 /ghost/api/v3/admin/users/me/?include=roles
(xhr)
GET 200 /ghost/api/v3/admin/site/
(xhr)
GET 200 /ghost/api/v3/admin/authentication/setup/
3
type
w.martinezq@uniandes.edu.co
4
get
input[name="password"]
5
type
AbcDefgHi#2021
6
get
button.login
7
click
(xhr)
POST 201 /ghost/api/v3/admin/session
8
wait
1000
(xhr)
GET 200 /ghost/api/v3/admin/config/
(xhr)
GET 200 /ghost/api/v3/admin/settings/?group=site,theme,private,members,portal,newsletter,email,amp,labs,slack,unsplash,views,firstpromoter
(xhr)
GET 200 /ghost/api/v3/admin/users/me/?include=roles
(xhr)
GET 200 /changelog.json
(xhr)
GET 200 /ghost/api/v3/admin/notifications/
(new url)
http://localhost:2370/ghost/#/site
9
get
div.gh-nav-bottom div[role="button"]
10
click
(uncaught exception)
TypeError: n.includes is not a function
TypeError
The following error originated from your application code, not from Cypress. It was caused by an unhandled promise rejection.

  > n.includes is not a function

When Cypress detects uncaught errors originating from your application it will automatically fail the current test.

This behavior is configurable, and you can choose to turn this off by listening to the uncaught:exception event.Learn more
View stack trace
 Print to console
Should show an error whether the new password is insecurefailed
TEST BODY
1
visit
http://localhost:2370/ghost/#/signin
2
get
input[name="identification"]
(xhr)
GET 403 /ghost/api/v3/admin/users/me/?include=roles
(xhr)
GET 200 /ghost/api/v3/admin/site/
(xhr)
GET 200 /ghost/api/v3/admin/authentication/setup/
3
type
w.martinezq@uniandes.edu.co
4
get
input[name="password"]
5
type
AbcDefgHi#2021
6
get
button.login
7
click
(xhr)
POST 201 /ghost/api/v3/admin/session
8
wait
1000
(xhr)
GET 200 /ghost/api/v3/admin/config/
(xhr)
GET 200 /ghost/api/v3/admin/settings/?group=site,theme,private,members,portal,newsletter,email,amp,labs,slack,unsplash,views,firstpromoter
(xhr)
GET 200 /ghost/api/v3/admin/users/me/?include=roles
(xhr)
GET 200 /changelog.json
(xhr)
GET 200 /ghost/api/v3/admin/notifications/
(new url)
http://localhost:2370/ghost/#/site
9
get
div.gh-nav-bottom div[role="button"]
10
click
(uncaught exception)
TypeError: n.includes is not a function
TypeError
The following error originated from your application code, not from Cypress. It was caused by an unhandled promise rejection.

  > n.includes is not a function

When Cypress detects uncaught errors originating from your application it will automatically fail the current test.

This behavior is configurable, and you can choose to turn this off by listening to the uncaught:exception event.Learn more
View stack trace
 Print to console
Should show an error whether the new password is insecurefailed
TEST BODY
1
visit
http://localhost:2370/ghost/#/signin
2
get
input[name="identification"]
(xhr)
GET 403 /ghost/api/v3/admin/users/me/?include=roles
(xhr)
GET 200 /ghost/api/v3/admin/site/
(xhr)
GET 200 /ghost/api/v3/admin/authentication/setup/
3
type
w.martinezq@uniandes.edu.co
4
get
input[name="password"]
5
type
AbcDefgHi#2021
6
get
button.login
7
click
(xhr)
POST 201 /ghost/api/v3/admin/session
8
wait
1000
(xhr)
GET 200 /ghost/api/v3/admin/config/
(xhr)
GET 200 /ghost/api/v3/admin/settings/?group=site,theme,private,members,portal,newsletter,email,amp,labs,slack,unsplash,views,firstpromoter
(xhr)
GET 200 /ghost/api/v3/admin/users/me/?include=roles
(xhr)
GET 200 /changelog.json
(xhr)
GET 200 /ghost/api/v3/admin/notifications/
(new url)
http://localhost:2370/ghost/#/site
9
get
div.gh-nav-bottom div[role="button"]
10
click
(uncaught exception)
TypeError: n.includes is not a function
TypeError
The following error originated from your application code, not from Cypress. It was caused by an unhandled promise rejection.

  > n.includes is not a function

When Cypress detects uncaught errors originating from your application it will automatically fail the current test.

This behavior is configurable, and you can choose to turn this off by listening to the uncaught:exception event.Learn more
View stack trace
 Print to console
Password Management :: Update the Password
Should show update the passwordfailed
TEST BODY
1
visit
http://localhost:2370/ghost/#/signin
2
get
input[name="identification"]
(xhr)
GET 403 /ghost/api/v3/admin/users/me/?include=roles
(xhr)
GET 200 /ghost/api/v3/admin/site/
(xhr)
GET 200 /ghost/api/v3/admin/authentication/setup/
3
type
w.martinezq@uniandes.edu.co
4
get
input[name="password"]
5
type
AbcDefgHi#2021
6
get
button.login
7
click
(xhr)
POST 201 /ghost/api/v3/admin/session
8
wait
1000
(xhr)
GET 200 /ghost/api/v3/admin/config/
(xhr)
GET 200 /ghost/api/v3/admin/settings/?group=site,theme,private,members,portal,newsletter,email,amp,labs,slack,unsplash,views,firstpromoter
(xhr)
GET 200 /ghost/api/v3/admin/users/me/?include=roles
(xhr)
GET 200 /changelog.json
(xhr)
GET 200 /ghost/api/v3/admin/notifications/
(new url)
http://localhost:2370/ghost/#/site
9
get
div.gh-nav-bottom div[role="button"]
10
click
(uncaught exception)
TypeError: n.includes is not a function
TypeError
The following error originated from your application code, not from Cypress. It was caused by an unhandled promise rejection.

  > n.includes is not a function

When Cypress detects uncaught errors originating from your application it will automatically fail the current test.

This behavior is configurable, and you can choose to turn this off by listening to the uncaught:exception event.Learn more
View stack trace
 Print to console
should not be able to login with old passwordfailed
TEST BODY
1
clearCookies
2
visit
http://localhost:2370/ghost/#/signin
3
reload
(xhr)
GET (canceled) /ghost/api/v3/admin/users/me/?include=roles
4
wait
2000
(xhr)
GET 403 /ghost/api/v3/admin/users/me/?include=roles
(xhr)
GET 200 /ghost/api/v3/admin/site/
(xhr)
GET 200 /ghost/api/v3/admin/authentication/setup/
5
get
input[name="identification"]
6
type
w.martinezq@uniandes.edu.co
7
get
input[name="password"]
8
type
AbcDefgHi#2021
9
get
button.login
10
click
(xhr)
POST 201 /ghost/api/v3/admin/session
11
wait
2000
(xhr)
GET 200 /ghost/api/v3/admin/config/
(xhr)
GET 200 /ghost/api/v3/admin/settings/?group=site,theme,private,members,portal,newsletter,email,amp,labs,slack,unsplash,views,firstpromoter
(xhr)
GET 200 /ghost/api/v3/admin/users/me/?include=roles
(xhr)
GET 200 /changelog.json
(xhr)
GET 200 /ghost/api/v3/admin/notifications/
(new url)
http://localhost:2370/ghost/#/site
12
get
p.main-error
0
AssertionError
Timed out retrying after 4000ms: Expected to find element: p.main-error, but never found it.
cypress/support/page-objects/login-page.js:23:15
  21 | 
  22 |   getErrorMsg() {
> 23 |     return cy.get(this.mainError);
     |               ^
  24 |   }
  25 |   
  26 |   getForgotButton() { 
View stack trace
 Print to console
