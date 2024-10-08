The **Mobile** part of this project is made with **Kotlin Android** with **Jetpack Compose**.

## Page Navigation

The application page navigation (internaly called Global Navigation) is made with the **Jetpack Compose Navigation** library.
With it, we can navigate between pages with a **single activity** and **multiple composables**.
Currently, the app has 3 **main** pages: **Login**, **Register** and **Main page**.

It is called **Global Navigation** because the **Main page** have a navbar that have its own navigation.

## Pages

### Login and Register Pages

These pages are the **first pages** that the user will see when they open the app. The user can either **login or register**.

The **default page** is the login page. If the **user is not logged in**, the app will redirect the user to the login page. If the user **don't have an account**, the user can click the register link "Don't have an account? Make one here" to **go to the register page**. Same goes for the register page with "Already have an account? Login here".

### Main Page

This page allows the display of others while keeping the **navigation bar**. Each element of the navigation bar allows a new page to be displayed. There are 4 different pages: the **"Home"** page, the **"Workspace"** page, the **"Explore"** page, and the **"Profile"** page.

#### Home Page

#### Workspace Page

This is the space where **actions** and **reactions** can be **manipulated**. This is done across three pages. The first page allows you to **create** or **modify action groups**. The second page is for **editing** an **action group**, **adding actions and reactions**. And the last page allows you to **make connections to different services**.

#### Explore Page

#### Profile Page

It is a page where the **user** has access to their **profile**. They can **modify** certain **information about themselves** or **manage connections** with their favorite services.
