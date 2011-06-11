# Doctrine DBAL Transport

There is an ongoing effort to implement a Doctrine DBAL transport for Jackalope. This transport would work with any database supported by Doctrine and have no dependency on Java / Apache Jackrabbit.

The target for this transport is to have a "easily getting started" implementation that is however not supporting all the features of JCR completely.

## Installation

After checking out the Jackalope project and updating the git submodule you have to checkout the DoctrineDBAL branch:

    git checkout DoctrineDBAL

## API-Test workflow

The API-Testsuite has hooks to implement your own fixture loader, which Doctrine does. Since the original API testsuite used JCR Document and SystemViews a converter script that helps with this task. The converted fixtures are written into **api-test/fixtures/doctrine**. The converted fixtures are committed into the repository and only have to be updated if the Document and SystemView fixtures change.

### Create PHPUnit Configuration doctrine.xml 

Put the follwing doctrine.xml into api-test/, adjust the pathes to Doctrine Common and DBAL.

Example:

    <phpunit backupGlobals="false"
             backupStaticAttributes="false"
             colors="false"
             convertErrorsToExceptions="true"
             convertNoticesToExceptions="true"
             convertWarningsToExceptions="true"
             processIsolation="false"
             stopOnFailure="false"
             syntaxCheck="false"
             bootstrap="bootstrap_doctrine.php">
        <php>
            <var name="jcr.user" value="admin" />
            <var name="jcr.pass" value="admin" />
            <var name="jcr.workspace" value="tests" />
            <!-- Path to Doctrine stuff for transport -->
            <var name="jcr.doctrine.loader" value="path/to/doctrine-common/lib/Doctrine/Common/ClassLoader.php" />
            <var name="jcr.doctrine.commondir" value="path/to/doctrine-common/lib" />
            <var name="jcr.doctrine.dbaldir" value="path/to/doctrine-dbal/lib" />
            <var name="jcr.doctrine.dbal.driver" value="pdo_mysql" />
            <var name="jcr.doctrine.dbal.username" value="root" />
            <var name="jcr.doctrine.dbal.password" value="" />
            <var name="jcr.doctrine.dbal.dbname" value="jcrtests" />
        </php>

        <testsuites>
            <testsuite name="phpCR">
                <directory>suite/tests/</directory>
            </testsuite>
        </testsuites>

        <filter>
            <whitelist>
                <directory>../</directory>
                <exclude>
                    <directory>../tests</directory>
                    <directory>.</directory>
                    <file>../src/jackalope/transport/curl.php</file>
                </exclude>
            </whitelist>
        </filter>
    </phpunit>

### Running the tests

You can run the api-tests by calling:

    cd api-test
    phpunit -c doctrine.xml 

This will likely cause fatal errors, so you have to restrict the running to specific (already working) directories:

    phpunit -c doctrine.xml suite/tests/04_Connecting
    phpunit -c doctrine.xml suite/tests/05_Reading
    phpunit -c doctrine.xml suite/tests/10_Writing

Also here there might be fatal errors and lots of failures. Don't be shocked, but we need to catch up with all the features of JCR/Apache Jackalope here to get the failure count down.

## DoctrineDBAL Transport

The code for the Doctrine transport is located in:

    src/Jackalope/Transport/DoctrineDBAL.php
    src/Jackalope/Transport/Doctrine/RepositorySchema.php

The first file contains all the relevant transport code, the second the doctrine schema that is required to run this.