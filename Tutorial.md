# Grading Script Tutorial

This page describes how to write a simple grading script.

1. [Preparing for Grading](#preparing-for-grading)
2. [Creating a Grading Script File](#creating-a-grading-script-file)
3. [Coding Test Commands for Grading](#coding-test-commands-for-grading)
4. [Scripting for Robo Grading](#scripting-for-robo-grading)

## Preparing for Grading

1. Choose an assignment folder on a computer to store student work.

2. Download the student submissions into the assignment folder using the `manager.html` page, or directly from your Learning Management System (LMS) like Canvas.

3. Run the `foldermaker.php` script. This script makes folders for each student and places their files into those folders. For example:

        foldermaker.php /path/to/test/directory /path/to/student/files

4. Run the `preparer.php` script. This script prepares each student submission for grading. For example:

        preparer.php /path/to/test/directory /path/to/student/files

5. You may optionally create a batch file or shell script to automate the preparation process.

    On Windows, make a batch file with a name like `prep.bat` and put the following in the file:

        @echo off
        php \path\to\autograder\foldermaker.php /path/to/homework/folders
        php \path\to\autograder\preparer.php /path/to/homework/folders
        pause
        echo on

    On Linux or Mac computers, make a shell script with a name like "TBD" (without the quotes) and put the following in the file:

        TBD

## Creating a Grading Script File

1. Choose a folder to store grading scripts like: `scripts`.

2. Start a PHP file and copy the following code into the file.

        <?php
        // Absolute path to grader superclass
        include_once "/path/to/autograder/grader.php";
        // Absolute path to student submissions
        define("TEST_DIR", "/path/to/student/folders");
        // Other string constants defined here

        $students = NULL; // NULL for all students
        //$students = array("parrished"); // list student folders to test

        class GradeRunner extends Grader {
            // Test commands to run for each student submission.
            function test() {
                // Example code next 3 lines; remove if desired
                $firstName = $this->getFirstName();
                $lastName = $this->getLastName();
                echo "\nRunning test() for student $firstName $lastName\n";
                // Add test commands here
            }
        }
        $grader = new GradeRunner(TEST_DIR, $students);
        $grader->runTest();
        ?>

3. Update the path the to `grader.php` file you installed in the installation.

        // Absolute path to grader superclass
        include_once "/path/to/autograder/grader.php";

4. Define a string constant with the path to the test directory.

        // Absolute path to student submissions
        define("TEST_DIR", "/path/to/student/folders");

5. List the student folders to test or assign NULL for all folders.

        $students = NULL; // NULL for all students
        //$students = array("parrished"); // list student folders to test

6. Place grading commands inside the `test()` function. We will look at how to code the grading commands in the following section.

For a full example grading file see the example files in the test folder:

- [script-hello.php](../blob/master/test/script-hello.php) : a simple example script
- [script-template.php](../blob/master/test/script-template.php) : a starter template

## Coding Test Commands for Grading

This section describes how to create tests for a student submission.

The test of a students work contains one or more test cases. The test cases are subclasses of class `TestCase`. We will look at several examples of `TestCase` subclasses. File `testcase.php` has all the documentation.

The Grader class has four functions for executing a `TestCase`. When executing a `TestCase`, the `Grader` records the results of the testing, such as scores and messages, in a `TestResult` object. The documentation for each function is shown below.

        /**
            Run a TestCase and record test items in $this->results.

            @param $testCase The TestCase to run.
            @param $condition Whether or not to run the TestCase.
            @return true if the TestCase ran and passed, otherwise false.
         */
        function run($testCase, $condition = true)

        /**
            Run a TestCase and add points plus a message if the test passes.

            @param $testCase The TestCase to run.
            @param $value The points to add when the TestCase passes.
            @param $msg The message to add when the TestCase passes.
            @param $condition Whether or not to run the TestCase.
            @return true if the TestCase ran and passed, otherwise false.
         */
        function pass($testCase, $value, $msg = "", $condition = true)

        /**
            Run a TestCase and add points plus a message if the test fails.

            @param $testCase The TestCase to run.
            @param $value The points to add when the TestCase fails.
            @param $msg The message to add when the TestCase fails.
            @param $condition Whether or not to run the TestCase.
            @return true if the TestCase ran and passed, otherwise false.
         */
        function fail($testCase, $value, $msg = "", $condition = true) {

        /**
            Run a TestCase and add points and a message if the test passes.

            @param $testCase The TestCase to run.
            @param $passPts The points to apply when the TestCase passes.
            @param $passMsg The message to post when the TestCase passes.
            @param $failPts The points to apply when the TestCase fails.
            @param $failMsg The message to post when the TestCase fails.
            @param $condition Whether or not to run the TestCase.
            @return true if the TestCase passed, otherwise false.
         */
        function passFail($testCase, $passPts, $passMsg, $failPts, $failMsg, $condition = true)

We use these functions when developing the scripts to test a student's work. In general there are six steps to creating a test script:

1. [Find the file to grade.](#1-find-the-file-to-grade)
2. [Compile source code (for compiled languages).](#2-compile-source-code)
3. [Run the code with defined input and save the output.](#3-run-the-code-with-defined-input-and-save-the-output)
4. [Check the output and comment on problems.](#4-check-the-output-and-comment-on-problems)
5. [Check the source code file for required elements.](#5-check-the-source-code-file-for-any-required-elements)
6. [Evaluate and score the combined test results.](#6-evaluate-and-score-the-combined-test-cases)

We will cover these steps in the following sections. Some of the steps are optional.

## 1. Find the file to grade

One can simply require students to use a specific name and give the students a score of zero (0) for files that are not named exactly correct. For example:

    $testFile = "hello.cpp";

However, students may make mistakes in spelling, capitalization and other errors so we may want to make some allowances. The `Grader` superclass contains a function to allow some variation in naming:

    /**
        Finds a single file in the current directory that most closely
        matches the $fileName, $glob and $contentRegEx. If multiple files
        match, then the file within the closest distance (minimum number of
        character changes in the name) is selected.

        @param $fileName The name of the file.
        @param $glob The glob file pattern to search within.
        @param $contentREList A list of regex patterns of file contents.
        @return the closest matching file name.
     */
    function findClosestFile($fileName, $glob = "*", $contentREList = "")

As an example of calling the function:

    // Find the test file
    $fileName = "hello.cpp";
    $glob = "[hH]el*.cpp";
    $contentRE = "/\bHell?o\b/";
    $testFile = $this->findClosestFile($fileName, $glob, $contentRE);

If we want to record the test file selected in the grade log, we may use the `Grader` method `writeGradeLog()`. All files ending in ".log" are collected into one grade.log file at the end of testing.

    $this->writeGradeLog("Testing file $testFile\n");

To allow for even more vague file naming, one may use the `FileFinder` class to find files. The `FileFinder` allows us to start with a glob and apply various filters to eliminate unlikely files. See the `FileFinder` class for documentation.

## 2. Compile source code

Compiling is a two step process.

1. First create a `TestCompileCPP` or `TestCompileJava` object for the file to compile like:

        $tc = new TestCompileCPP($testFile);

    The `TestCompileCPP` is a `TestCase` subclass that knows how to compile C++ files. A similar `TestCompileJava` exists for Java code files. The `TestCase` subclasses are the various testing modules available to the autograde system.

2. The second step is to execute the `TestCompileCPP` object and record test results using **one** of the `Grader` functions like:

        $compiles = $this->run($tc);
        $pts = 5;
        $compiles = $this->pass($tc, $pts, "Compiled $testFile");
        $compiles = $this->fail($tc, -$pts, "Did not compile: $testFile");

    The variable `$pts` in the above is the number of points to add if the test case passes or fails. Use a negative value to subtract points as shown.

    We may nest test cases in the function calls to both create and execute a test case like:

        $compiles = $this->run(new TestCompileCPP($testFile));

    If we want to remove all compiled files before compiling, we may call the `deleteGlobRec()` utility function like the following:

        deleteGlobRec("*.[eE][xX][eE]", $this->dir); // Windows executable
        deleteGlobRec("*.o", $this->dir);   // Object files

    The function `deleteGlobRec()` is documented in the `util.php` file.

## 3. Run the code with defined input and save the output.

We now run the compiled file with defined input and save the output. The `Grader` class has a function to run and log commands.

    /**
        Runs $testCmd and logs the output in $outFile.

        @param $testCmd The test command to run.
        @param $outFile The file in which to save the output.
        @param $cond Whether or not to run the $testCmd.
        @param $timeout The max number of seconds to run before terminating.
        @return the output written to the log file
        NTR: does not timeout if held by cin statement.
     */
    function runLogCmd($testCmd, $outFile="out.log", $cond=true, $timeout=5)

The `$testCmd` variable is the command you would use if running at the command line in a terminal window. Like most grading systems, **Autograder** uses input and output redirection at the command line. For example, if we wanted to run the `hello` executable file with input redirection from an input file, we would type:

    $this->runLogCmd("hello < ../../files/input1.txt");

Oftentimes, students do not use the correct file name. Also, students may put their work in subfolders. Thus we can capture the correct filename from our `$testFile` variable from step 1 with some PHP commands like:

    // Find executable file
    $path = dirname($testFile);
    if ($path == NULL) $path =".";
    $exe = $path.DIRECTORY_SEPARATOR."$baseName.exe";

Once we know the executable pathname, we construct a more robust output command and call the `runLogCmd()` function like:

    // Execute with predefined input.
    $cmd = "$exe < ../../files/input1.txt";
    $this->runLogCmd($cmd, "out.log", true, 5);

Usually, we want to try to run the file only if the code compiled. We can start with a simple test of the `compiles` property set by `TestCompileCPP`. Then include the rest of the code for a script with all the options like:

    if ($this->getProperty("compiles")) {
        // Find executable file
        $path = dirname($testFile);
        if ($path == NULL) $path =".";
        $exe = $path.DIRECTORY_SEPARATOR."$baseName.exe";
        // Execute with predefined input.
        $cmd = "$exe < ../../files/input1.txt";
        $this->runLogCmd($cmd, "out1.log", true, 3);
    //...

The output from running the command is saved in the `out1.log` file, which we can examine for correctness as shown in the next section.

## 4. Check the output and comment on problems.

We use one or more test cases to check the output, assign a score, and comment on problems. The test cases are subclasses of class `TestCase`. We look at several examples of `TestCase` subclasses in this section. File `testcase.php` has all the documentation.

Before we apply a test case, we find it convenient to load the output file into a `FileContents` object.

    $fc1 = new FileContents("out1.log");

A `FileContents` object allows us to preprocess the data file (`out1.log`) to prepare it for testing. As an example, when we execute the `runLogCmd()` function, it adds the following identifying information to the start of the file:

    *Command: .\hello.exe < ../../input/input1.txt
    Results: (out1.log)


We do not want these lines of information to interfere with our test cases. Thus, we remove the first three lines of the data file with a command:

    $fc1->removeLines(0, 3);

The `FileContents` class has several other methods for manipulating the contents of a file. These methods are documented in the `filecontents.php` file.

We can apply many test cases to the output. A fairly easy test case is to compare the student output against the output of the instructor's solution using `TestCompareFiles`.

    // Compare student output against instructor's solution output
    $outFC1 = new FileContents("../../files/compare1.txt");
    $tc = new TestCompareFiles($fc1, $outFC1);
    $this->fail($tc, -6, "Wrong output for: $testFile");

If we want to provide feedback with more detail, we use other test cases such as `TestMatch`. A `TestMatch` will search a `FileContent` object for a matching regular expression. We use one of the three functions for executing a `TestCase` to provide commentary and apply points.

    // More detailed test cases
    $tc = new TestMatch("/Hello/", $outFC1);
    $this->fail($tc, -1, "Missing the word \"Hello\"");
    $tc = new TestMatch("/Indigo/", $outFC1);
    $this->fail($tc, -5, "Missing name");

## 5. Check the source code file for any required elements.

As with the program output, we may optionally apply test cases against the source code file. For example, we can load the source code into a `FileContents` object.

    $tfc = new FileContents($testFile);

To make sure our code is not confused by comments, we strip the source code of all comments, like:

    $tfc->stripComments();

After preparing the source code file, we can search for required code elements. For example, the following verifies the use of a cin statement:

    $tc = new TestMatch("/\bcin\b/", $tfc);
    $this->fail($tc, -5, "Missing cin statement", $testFile);

Notice the fourth argument of `$testFile` in the last line above. The method `findClosestFile()` may return an empty string, which PHP will interpret as false in a Boolean context. By adding the fourth argument, we are adding a test condition to prevent executing the `fail()` method when there is no source code file and adding a meaningless comment about missing code.

## 6. Evaluate and score the combined test cases.

After applying the test cases, we evaluate the results using an `Evaluator`. An evaluator can sum up the points or look for certain results in a section. For example, the `ValueEvaluator` calculates a score by summing the points assigned to each test and subtracting from an initial score. We then apply the evaluator using the `report()` method of the Grader class.

    $eval = new ValueEvaluator(10, 10, $compiles ? 1 : 0);
    $score = $this->report($eval, "Score for $testFile:");

An evaluator also ends one section of the test and allows you to go on to test other items or files. For example, we could have separated the example tests into compiling, execution and code compliance sections with a different evaluator for each section. This allows us to structure rubrics in a flexible manner.

We may finish a script by calling the `reportOverall()` method of `Grader` to provide a comment based on an overall percentage. This provides an "executive summary" for the student.

See the complete test script in the file: [script-hello.php](../blob/master/test/script-hello.php).

# Scripting for Robo Grading

We can easily convert a grading script for fully automated (robo) grading. The steps are:

- download student submissions from Canvas
- run the grading script
- upload the grade and feedback to Canvas

The second step is the same as other grading scripts. All we need to do is add a few commands for the first and last parts.

### 1. Add Script Includes

Add two new includes for the setup scripts:

    require_once '/Path/To/autograder/includes/foldermaker.php';
    require_once '/Path/To/autograder/includes/fileremover.php';

### 2. Identify the Course and Assignment ID

We can get the course ID and assignment ID from the manager application (manager.html). Once we know the numbers we add them to the top of the script, usually after the `TEST_DIR`, like:

    define('TEST_DIR', '/path/to/student/files');
    define('CID', '1234');  // Couse ID from Autograde Manager
    define('AID', '56789'); // Assignment ID from Autograde Manager

### 3. Download and Prepare Student Files

Update the grading script to download ungraded student submissions from Canvas to a grading folder and run the setup commands. For this we override the `startTest()` function like:

    // Setup test environment to run before any grading.
    function startTest() {
        deleteAllFolders(TEST_DIR);
        // false means ungraded assignments only
        $numDL = downloadAssignments(CID, AID, TEST_DIR, false);
        if ($numDL == 0) die("No student files to process, exiting\n");
        makeFolders(TEST_DIR);
        removeFiles(TEST_DIR, array("compile.log", "*.[eE][xX][eE]", "*.o"));
        parent::startTest(); // create list of files to grade
    }

### 4. Upload the Grading Results

After grading is completed, upload the grade and feedback to canvas by overriding the `finishTest()` function like:

    // Tear down test environment after all tests
    function finishTest() {
        uploadGrade(CID, AID, TEST_DIR, 'grade.log');
        echo "Finished uploading files.\n";
        parent::finishTest();
    }

### 5. Execute the Script Repeatedly

Schedule the script to repeat every X minutes using cron (Linux, Mac), launchd (Mac) or Task Scheduler (Windows).

For example, use crontab to setup a cron job:

    crontab -e

The comments at the top of the file explain how it works. For example, to run the `testauto.php` script every five minutes add a schedule line like this:

`*/5 * * * * /usr/bin/php /home/username/autograder/test/testauto.php >> /home/username/autograder/test/autofiles/testauto.log 2>&1`

Save the file, exit crontab and the job will run.

To verify the cron job is running:

    sudo grep -i CRON /var/log/syslog

To stop executing the cron job, edit the crontab file and comment out or remove the schedule line.

To test robo grading scripts, use a Test Student account. In Canvas:

  1. Open your course and select Settings.
  2. Select "Student View".
  3. As the Test Student, upload an assignment.
  4. Run the robo grader and you should see the grade appear in Canvas.

When you leave Student View and revert to the instructor role, you will see that Test Student has a grade and feedback.

