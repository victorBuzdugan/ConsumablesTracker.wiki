# User
A user is a normal user without administrative rights.

## Authentification

### Registering
Follow the `Register` link in the main menu and provide a username and password (follow the highlighted rules). If the username is available an alert message will tell you that a registration request was sent and you will be redirected to the [login](https://github.com/victorBuzdugan/ConsumablesTracker/wiki/Home#login) page.

Contact an admin in order to approve your registration.

### Login
Enter your username and password. If you don't have a registration request pending and the credentials are correct you will be redirected to the main page.

### Change password
Follow the `Change password` link in the main menu. After successfully providing the old password and a new password (follow the highlighted rules) you will be logged out and redirected to the [login](https://github.com/victorBuzdugan/ConsumablesTracker/wiki/Home#login) page. An alert message will confirm that your password was changed.

## Inventorying

### Request inventory check
If you see a `Request inventory` button on the main page you can request a inventory check by pressing it. Following the `Inventory` link in main menu will display an alert that you inventory check is not required, the swiches and the submit button will be greyed out.

If you see a yellow `You requested a inventory check` text then it means you sent an inventory request. Following the `Inventory` link in main menu will display an alert that you inventory check is not required, the swiches and the submit button will be greyed out. Contact an admin in order to release inventory check for you.

If you see a red `Check inventory` link on the main page that means you need to check inventory. Click on this link or the `Inventory` link in main menu and proceed with inventorying.

### Inventorying
After an admin has approved inventory check proceed to `Inventory` page by following the link in main menu or the red `Check inventory` link on the main page.
The swiches will not be greyed out and the submit button will display `Submit inventory`. Critical products are displayed in red.

Proceed with inventorying selecting to order only the products that are less than the minimal stock displayed. If all the products assigned to you are above the minimal stock don't select anything. After finishing inventorying press the `Submit inventory` button. You will be redirected to the main page and an alert message will tell you that you successfully submitted the inventory.

# Admin
An admin is a user with administrative rights.

## Authentification
Authentification is similar to [user authentification](https://github.com/victorBuzdugan/ConsumablesTracker/wiki/Home#authentification) with the following difference: an admin requests registration as a 'normal' user and is given administrative rights by another admin in the `Edit user` page

## Inventorying

### Request inventory check
Admins cannot request inventory check. Click on your name in the main page switch `Inventory check` to on and press `Update` button. You can now check inventory.

You should see a red `Check inventory` link on the main page that means you need to check inventory. Click on this link or the `Inventory` link in main menu and proceed with inventorying.

### Inventorying
Inventory check is identical to 'normal' [user inventorying](https://github.com/victorBuzdugan/ConsumablesTracker/wiki/Home#authentification).