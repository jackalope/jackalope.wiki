h1. Setting up the Jackrabbit Backend

See [[Running a Jackrabbit server]]

The default configuration assumes that jackrabbit runs on localhost, port 8080.

h3. Test workspace
* *Either follow the "Jackrabbit Doc":http://jackrabbit.apache.org/jackrabbit-configuration.html#JackrabbitConfiguration-Workspaceconfiguration
* *Or download the test workspace* on the Liip wiki : "https://fosswiki.liip.ch/download/attachments/11501816/test_workspace.tar.bz2":https://fosswiki.liip.ch/download/attachments/11501816/test_workspace.tar.bz2

Unpack and copy the tests directory into your jackrabbit/workspaces/ directory. Then *restart jackrabbit*.

h3. Running the tests
* Make sure jackrabbit is running.
* In the root folder, run ```phpunit -c tests/phpunit_jackrabbit.xml.dist```. If you need to adjust configuration, copy that dist file to phpunit.xml.
* Normally the tests are kept in a non-failing state



h2. Possible errors

If you get :
```bash
FPHP Fatal error:  Uncaught exception 'PHPCR\NoSuchWorkspaceException' with message 'HTTP 409: tests' in /home/fabriceb/dev/sfcmf/jackalope/src/jackalope/transport/DavexClient.php:393
Stack trace:
#0 /home/fabriceb/dev/sfcmf/jackalope/src/jackalope/transport/DavexClient.php(104): jackalope\transport\DavexClient->getDomFromBackend('PROPFIND', 'http://localhos...', '<?xml version="...')
#1 /home/fabriceb/dev/sfcmf/jackalope/src/jackalope/Repository.php(57): jackalope\transport\DavexClient->login(Object(PHPCR_SimpleCredentials), 'tests')
#2 /home/fabriceb/dev/sfcmf/jackalope/api-test/bootstrap.php(67): jackalope\Repository->login(Object(PHPCR_SimpleCredentials), 'tests')
#3 /home/fabriceb/dev/sfcmf/jackalope/api-test/suite/inc/baseCase.php(25): getJCRSession(Array)
#4 [internal function]: jackalope_baseCase::setupBeforeClass()
#5 /usr/share/php/PHPUnit/Framework/TestSuite.php(648): call_user_func(Array)
#6 /usr/share/php/PHPUnit/Framework/TestSuite.php(688): PHPUnit_Framework_TestSuite->run(Object(PHPUnit_Framework_TestResult), fa in /home/fabriceb/dev/sfcmf/jackalope/src/jackalope/transport/DavexClient.php on line 393
```
Check that you have copied correctly the tests workspace into your jackrabbit/workspace directory *and* that you restarted the jackrabbit server afterwards

h2. Implementation Documentation

To hack on Jackalope, you might want to read the documentation of the protocol used between Jackalope and the Jackrabbit backend. We have 2 files to download:

* [[jcr-webdav.doc|https://fosswiki.liip.ch/download/attachments/11501816/jcr-webdav_read.doc]]
* [[jcr-webdav-protocol.doc|https://fosswiki.liip.ch/download/attachments/11501816/JCR_Webdav_Protocol.doc]]