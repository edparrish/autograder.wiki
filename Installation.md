# Getting Started

The Autograde system makes use of a web server for the manager.html page. The manager.html page provides a control panel for the grading process. PHP is required for the scripts. In addition, the grading system makes use of a MySQL database for some TestCase operations.

To install the web server, PHP and MySQL, I suggest using [XAMPP](https://www.apachefriends.org/index.html). XAMPP is a free open-source package that makes installation of Apache, MySQL and PHP very easy. XAMPP is not a "production" level server, but you do not want to publicly serve the grading code anyway.

## Installing the Grading System

1. Create or locate a folder that is accessible by the web server for the grading system code files.

    If you do not want to make use of the management page or robograding options, then the grading code may be placed anywhere.

2. Go to the site <https://github.com/edparrish/autograder>.

3. Click the **Clone or download** button and click the **Download ZIP** link and save the zip file to the code folder you identified in step 1.

4. Unzip (Extract All) the downloaded zip file.

5. Setup the manager.html page by opening the canvasAPI.php file in the "ajax" subfolder and updating the following as described below.

        a. $canvasDomain
        b. $token

6. The `$canvasDomain` is the URL for the Canvas API for your college. For Cabrillo College this URL would be:
    [https://cabrillo.instructure.com/api/v1]

7. The `$token` is a cryptographically unique string of characters and numbers you must generate in Canvas. To generate the token, login to Canvas, go to "Accounts" and "Settings" and click on the "New Access Token" button. Copy the long string into the `canvasAPI.php` file and assign it to `$token`.

8. Some test cases may use a database, like `TestCodeLab` and `TestCompareSQL`. To set up the database, fill in the data in `dbconvars.php` located in the includes folder. You need to set up a database account for access by the script.
