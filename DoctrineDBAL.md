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

## Development: API-Test workflow

The API-Testsuite has hooks to implement your own fixture loader, which Doctrine does. Since the original API testsuite used JCR Document and SystemViews the converter script ``tests/convert_doctrine_fixtures.php`` helps with this task. The converted fixtures are written into **tests/fixtures/doctrine**. The converted fixtures are not tracked in the repository, you should regenerate them whenever the fixtures in tests/phpcr-api/fixtures change.

### Create PHPUnit Configuration

There is a phpunit_doctrinedbal.xml.dist file in the tests/ folder. Copy that to phpunit.xml and adjust settings as you need them.

To setup a new mysql database to run the tests against, you can do something like - or use your favorite GUI frontend

    sudo mysqladmin -u root -p  create jackalope_doctrine
    echo "grant all privileges on jackalope_doctrine.* to 'jackalope'@'localhost' identified by '1234test'; flush privileges;" | mysql -u root -p


### Running the tests

You can run the tests by calling:

    cd tests
    phpunit -c phpunit.xml phpcr-api/

There might occasionally be fatal errors and lots of failures. Don't be shocked, but we need to catch up with all the features the Jackrabbit backend provides to get the failure count down.

**Read more about the tests in the [README file in the tests folder](https://github.com/jackalope/jackalope/blob/master/tests/README.md)**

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