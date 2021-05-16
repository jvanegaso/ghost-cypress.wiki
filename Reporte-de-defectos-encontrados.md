## Ejecución de test en versión 3.3.0

## Total Test: 24, Positivos: 22, Negativos: 4, Tiempo: 134 segundos.


| Grupo           | Nombre Test| Resultado| Comentario|
| ------------ | --------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ | ------- |
| Create and Publish page | Should create a page and publish it!| failed| TEST BODY 1 visit http://localhost:2368/ghost/#/signin 2 get input[name="identification"] (xhr) GET 403 /ghost/api/v3/admin/users/me/?include=roles (xhr) GET 200 /ghost/api/v3/admin/site/ (xhr) GET 200 /ghost/api/v3/admin/authentication/setup/3type w.martinezq@uniandes.edu.co 4 get input[name="password"] 5 type AbcDefgHi#2021 6 get button.login 7 click (xhr) POST 201 /ghost/api/v3/admin/session 8 visit http://localhost:2368/ghost/#/pages (xhr) GET 200 ghost/api/v3/admin/authentication/setup/ 9 get .gh-editor-title.ember-text-area.gh-input.ember-view 0 (new url) http://localhost:2368/ghost/#/signin (xhr) GET 200 /ghost/api/v3/admin/config/ (xhr) GET 200 /ghost/api/v3/admin/settings/?type=blog,theme,private,members,bulk_email (xhr) GET 200 ghost/api/v3/admin/users/me/?include=roles (xhr) GET 200 /changelog.json (xhr) GET 200 /ghost/api/v3/admin/notifications/ (xhr) GET 200 ghost/api/v3/admin/pages/?limit=30&page=1&filter=status [draft,scheduled,published] (xhr) GET 200 /ghost/api/v3/admin/tags/?limit=all (xhr) GET 200 /ghost/api/v3/admin/users/?limit=all&include=roles (new url) http://localhost:2368/ghost/#/pages AssertionError Timed out retrying after 4000ms: Expected to find element: .gh-editor-title.ember-text-area.gh-input.ember-view, but never found it. cypress/support/page-objects/publish-page.js:10:19    8      9      getPageTittle() { > 10          return cy.get('.gh-editor-title.ember-text-area.gh-input.ember-view'); ^ 11      }   12    13     getPanelPage() {  View stack trace  Print to console|
Delete page
Should delete a page!failed
TEST BODY
1
visit
http://localhost:2368/ghost/#/signin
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
(xhr)
GET 200 /ghost/api/v3/admin/authentication/setup/
9
get
.gh-content-entry-title
0
(new url)
http://localhost:2368/ghost/#/signin
(xhr)
GET 200 /ghost/api/v3/admin/config/
(xhr)
GET 200 /ghost/api/v3/admin/settings/?type=blog,theme,private,members,bulk_email
(xhr)
GET 200 /ghost/api/v3/admin/users/me/?include=roles
(xhr)
GET 200 /changelog.json
(xhr)
GET 200 /ghost/api/v3/admin/notifications/
(xhr)
GET 200 /ghost/api/v3/admin/pages/?limit=30&page=1&filter=status:[draft,scheduled,published]
(xhr)
GET 200 /ghost/api/v3/admin/tags/?limit=all
(xhr)
GET 200 /ghost/api/v3/admin/users/?limit=all&include=roles
(new url)
http://localhost:2368/ghost/#/pages
AssertionError
Timed out retrying after 4000ms: Expected to find element: .gh-content-entry-title, but never found it.
cypress/support/page-objects/delete-page.js:7:19
   5 | 
   6 |     getMiniPageTittle() {
>  7 |         return cy.get('.gh-content-entry-title');
     |                   ^
   8 |     }
   9 | 
  10 |     getPostSettings() { 
View stack trace
 Print to console
UnPublishPage page
Should delete a page!failed
TEST BODY
1
visit
http://localhost:2368/ghost/#/signin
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
(xhr)
GET 200 /ghost/api/v3/admin/authentication/setup/
9
get
.gh-content-entry-title
0
(new url)
http://localhost:2368/ghost/#/signin
(xhr)
GET 200 /ghost/api/v3/admin/config/
(xhr)
GET 200 /ghost/api/v3/admin/settings/?type=blog,theme,private,members,bulk_email
(xhr)
GET 200 /ghost/api/v3/admin/users/me/?include=roles
(xhr)
GET 200 /changelog.json
(xhr)
GET 200 /ghost/api/v3/admin/notifications/
(xhr)
GET 200 /ghost/api/v3/admin/pages/?limit=30&page=1&filter=status:[draft,scheduled,published]
(xhr)
GET 200 /ghost/api/v3/admin/tags/?limit=all
(xhr)
GET 200 /ghost/api/v3/admin/users/?limit=all&include=roles
(new url)
http://localhost:2368/ghost/#/pages
AssertionError
Timed out retrying after 4000ms: Expected to find element: .gh-content-entry-title, but never found it.
cypress/support/page-objects/unpublish-page.js:6:19
  4 | 
  5 |     getMiniPageTittle() {
> 6 |         return cy.get('.gh-content-entry-title');
    |                   ^
  7 |     }
  8 | 
  9 |     getUnPublishSelector() { 
View stack trace
 Print to console
Gestion de post
Deberia publicar el post de manera correcta
Crear el post con el titulofailed
BEFORE ALL
1
visit
http://localhost:2368/ghost/#/signin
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
http://localhost:2368/ghost/#/signin
2
get
input[name="identification"]
3
type
w.martinezq@uniandes.edu.co
(xhr)
GET 200 /ghost/api/v3/admin/config/
(xhr)
GET 200 /ghost/api/v3/admin/settings/?type=blog,theme,private,members,bulk_email
(xhr)
GET 200 /ghost/api/v3/admin/users/me/?include=roles
(xhr)
GET 200 /changelog.json
(xhr)
GET 200 /ghost/api/v3/admin/notifications/
(new url)
http://localhost:2368/ghost/#/site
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
Should block the user to go to /site page if session is no longer activepassed
Password Management :: Handle errors
Should show an error in both, Old password and New password inputs, when those values are emptypassed
Should show an error whether the new password and old password doesnt matchpassed
Should show an error whether the new password contains less than 10 characterspassed
Should show an error whether the new password is insecurepassed
Should show an error whether the new password is insecurepassed
Password Management :: Update the Password
Should show update the passwordpassed
should not be able to login with old password

## Ejecución de test en versión 3.4

## Total Test: 26, Positivos: 14, Negativos: 12, Tiempo: 123 segundos.


| Grupo           | Nombre Test| Resultado| Comentario|
| ------------ | --------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ | ------- |
| | | | 

