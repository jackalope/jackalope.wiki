# Doctrine DBAL Transport

There is an ongoing effort to implement a Doctrine DBAL transport for Jackalope. This transport would work with any database supported by Doctrine and have no dependency on Java / Apache Jackrabbit.

The Jackalope Doctrine transport implements the PHPCR API with a database backend using Doctrine DBAL as access and abstraction layer.

The target for this transport is to have a "easily getting started" implementation that is however not supporting all the features of JCR completely.

Contents of this wiki page:

* Installation
* Development: API Test-Workflow
* Transport Architecture
* Bootstrapping
* Sandbox Example

## Installation

After checking out the Jackalope project and updating the git submodule you have to checkout the DoctrineDBAL branch:

    git clone git://github.com/doctrine/dbal.git doctrine-dbal
    cd doctrine-dbal
    git submodule update --init
    cd ..
    git clone git://github.com/jackalope/jackalope.git jackalope
    cd jackalope
    git submodule update --init
    git checkout DoctrineDBAL

## Development: API-Test workflow

The API-Testsuite has hooks to implement your own fixture loader, which Doctrine does. Since the original API testsuite used JCR Document and SystemViews the converter script ``api-test/convert_doctrine_fixtures.php`` helps with this task. The converted fixtures are written into **api-test/fixtures/doctrine**. The converted fixtures are committed into the repository and only have to be updated if the Document and SystemView fixtures change.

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
            <var name="phpcr.user" value="admin" />
            <var name="phpcr.pass" value="admin" />
            <var name="phpcr.workspace" value="tests" />
            <!-- Path to Doctrine stuff for transport -->
            <var name="phpcr.doctrine.loader" value="path/to/doctrine-common/lib/Doctrine/Common/ClassLoader.php" />
            <var name="phpcr.doctrine.commondir" value="path/to/doctrine-common/lib" />
            <var name="phpcr.doctrine.dbaldir" value="path/to/doctrine-dbal/lib" />
            <var name="phpcr.doctrine.dbal.driver" value="pdo_mysql" />
            <var name="phpcr.doctrine.dbal.username" value="root" />
            <var name="phpcr.doctrine.dbal.password" value="" />
            <var name="phpcr.doctrine.dbal.dbname" value="phpcr_tests" />
        </php>

        <testsuites>
            <testsuite name="phpcr">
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

## Transport Architecture

The code for the Doctrine transport is located in:

    src/Jackalope/Transport/Doctrine/DoctrineTransport.php
    src/Jackalope/Transport/Doctrine/RepositorySchema.php

The first file contains all the relevant transport code, the second the doctrine schema that is required to run this.

## Bootstrapping

    <?php
    // autoloading
    require_once "path/to/doctrine-common/lib/Doctrine/Common/ClassLoader.php";
    require_once "path/to/src/Jackalope/autoloader.php";

    $loader = new \Doctrine\Common\ClassLoader("Doctrine\Common", "path/to/doctrine-common/lib");
    $loader->register();
    $loader = new \Doctrine\Common\ClassLoader("Doctrine\DBAL", "path/to/doctrine-dbal/lib");
    $loader->register();

    // Bootstrap Doctrine
    $dbConn = \Doctrine\DBAL\DriverManager::getConnection(array(
        'driver'    => "pdo_mysql",
        'host'      => "localhost",
        'user'      => "root",
        'password'  => "",
        'dbname'    => "jackalope",
    ));

    // only necessary on the first run, creates the database:
    $schema = \Jackalope\Transport\DoctrineDBAL\RepositorySchema::create();
    foreach ($schema->toSQL($dbConn->getDatabasePlatform()) AS $sql) {
        $dbConn->exec($sql);
    }

    // Create Jackalope
    $transport = new \Jackalope\Transport\DoctrineDBAL\DoctrineDBALTransport($dbConn);
    $repository = new \Jackalope\Repository(null, null, $transport);

## Creating your first Workspace

Using $transport from above you have to create the initial workspace:

    <?php
    $transport->createWorkspace('default');

## Getting started

Now you have a 'default' workspace and can start changing stuff:

    <?php

    $session = $repository->login(new \PHPCR\SimpleCredentials("foo", "bar"), "default"); // credentials dont matter
    $rootNode = $session->getNode("/");
    $whitewashing = $rootNode->addNode("www-whitewashing-de");
    $session->save();

    $posts = $whitewashing->addNode("posts");
    $session->save();

    $post = $posts->addNode("welcome-to-blog");
    $post->addMixin("mix:title");
    $post->setProperty("jcr:title", "Welcome to my Blog!");
    $post->setProperty("jcr:description", "This is the first post on my blog!Do you like it?");

    $session->save();