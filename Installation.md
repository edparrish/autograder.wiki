# Autograder Installation

This page describes how to install and set up Autograder.

1. [Getting Started](#getting-started)
2. [Installing the Core Autograder System](#installing-the-core-autograder-system)
3. [Configuring the Database](#configuring-the-database)
4. [Configuring the Autograde Manager](#configuring-the-autograde-manager)
5. [Configuring Robo Grading](#configuring-robo-grading)
6. [Configuring Git Updates](#configuring-git-updates)

## Getting Started

The Autograder system uses PHP scripts for grading. Thus you will need PHP installed at a minimum. Naturally, you will need to install compilers or interpreters for any programs you plan to grade in addition to PHP. This minimal configuration is enough in many cases.

Some test cases make use of a SQL database such as testing SQL statements and parsing CSV files. To enable these test cases, you need to install a database such as MySQL installed.

In addition, Autograder provides a control panel in the `manager.html` file that simplifies downloading assignment files from and uploading feedback to a Learning Management System (LMS) such as Canvas. The `manager.html` page needs a local web server that will run PHP scripts, so a web server should be installed too.

To install the web server, PHP and MySQL, I suggest using <a href="https://www.apachefriends.org/index.html" target="_blank">XAMPP</a>. XAMPP is a free open-source package that makes installation of Apache, MySQL and PHP very easy. XAMPP is not a "production" level server, but you do not want to publicly serve the grading code anyway.

Some computers, like the Apple MacBook Pro, have Apache and PHP already installed. You may prefer to make use of these preinstalled components and fill in the missing pieces instead. Another option for the Mac is to use [MAMP](https://www.mamp.info/en/)

## Installing the Core Autograder System

1. Find or create a folder for the grading system code files.

    The code files will all be placed in a directory named `autograder`.

2. Download the code files from <https://github.com/edparrish/autograder>.

    - If you have a desktop version of git installed, click the **Clone or download** button and select **Open in Desktop**.

    - Or if you have git installed at the command line, open a Terminal window and checkout (clone) with git using:

        `git clone https://github.com/edparrish/autograder.git`

    - Otherwise, click the **Clone or download** button, select the **Download ZIP** link, save the zip file to the desired code folder, and unzip (Extract All) the downloaded zip file.

3. Test the installation by running the `testinstall.php` file in the `test` directory.

        php testinstall.php

    If you are grading C++ assignments, test your installation by running the `testcpp.php` file as well. The script will compile and test the output of a C++ file.

        php testcpp.php

## Configuring the Database

Some test cases may use a database, such as `TestCodeLab` and `TestCompareSQL`. To set up the database, you need to set up a database account and database for access by the script. Then in the `includes` folder, rename `dbconvars-template.php` to `dbconvars.php` and fill in the data.

Test the installation by running the `testdb.php` file in the `test` directory.

    php testdb.php

## Configuring the Autograde Manager

Autograder provides an optional management panel in `manager.html` that simplifies downloading assignment files from and uploading feedback to the Canvas LMS.

The manager application has the following directory structure:

    manger.html
      |- ajax folder and file(s)
      |- css folder and file(s)
      |- js folder and file(s)

1. In order to communicate with Canvas or another LMS, first enable or install php curl.

    **Windows XAMPP:**

        1. Go to XAMPP folder: C:\xampp\php.

        2. Find php.ini file.

        3. Open it and remove semicolon before `php_curl.dll`

            ;extension=php_curl.dll

            becomes:

            extension=php_curl.dll.

        4. Restart Apache before refreshing the page.

    **Ubuntu:** In a terminal windows type `sudo apt-get install php-curl`

2. Next put the manager files into a convenient subdirectory of the web server main directory using a technique like one of the following:

    - Copy the `manager.html` file and its associated subdirectories with their files, from the Autograder directory to the web server main directory.

    - Set a symbolic link from the web server directory to the Autograder directory.

    - Change the apache configuration files to include a path to the Autograder directory.

3. Configure the manager by opening the `canvasAPI-config.php` file in the `ajax` subfolder and updating the following information as described below.

        a. $canvasDomain
        b. $token
        c. TIMEZONE

4. The `$canvasDomain` is the URL for the Canvas API for your college. For Cabrillo College this URL would be:

    `https://cabrillo.instructure.com/api/v1`

5. The `$token` is a cryptographically unique string of characters and numbers you must generate in Canvas. To generate the token, login to Canvas, go to "Accounts" and "Settings" and click on the "New Access Token" button. Copy the long string into the `canvasAPI.php` file and assign it to `$token`.

6. To display the correct date and time, update the TIMEZONE setting. For supported timezones see: <http://php.net/manual/en/timezones.php>

Test the **Autograde Manager** web page by opening the `manager.html` page from localhost. Select a course in the drop-down box and view the assignments.

Make sure to save a copy of the configuration settings in case of problems.

## Configuring Robo Grading

The idea behind fully automatic (robo) grading is to allow student to test their work multiple times before it is due. Allowing students to test their solutions before the final submission enables them to correct errors and better understand requirements. Iteration is part of programming or any discipline that requires refinement of a work product.

To download from or upload to Canvas or another LMS, we must first enable or install php curl as described in [Configuring the Autograde Manager](#configuring-the-autograde-manager). No other configuration is required.

We can test that robo grading works correctly with the `testauto.php` file. Follow the instructions in the file.

    php testauto.php

## Configuring Git Updates

If you use `git` to install and update Autograder, useful files to exclude from updating are:

    # ignore binary and compiled files
    *.class
    *.exe
    *.[oa]

    # ignore generated and temporary files
    *~
    *- Copy.*
    *.log
    *.bat
    *.html

    # ignore configuration files
    dbconvars.php

Add this list to the `exclude` file in the folder `.git/info/` of Autograder.
